# Plan: firma de la imagen, smoke posdespliegue y timer de canales (`desplegar-firma-canales`, spec desplegar §4.5 y §4.3.2)

Repo `infra-contabo`, worktree `/home/cesar/ai-worktrees/infra-contabo-desplegar-firma-canales`, rama
`feature/desplegar-firma-canales`. Solo Hefesto. Solo commits locales (`git commit --only -- <rutas>`): nada de push,
PR, CI, `make apply` ni `make check`. Ningún test toca GHCR, sigstore, GitHub, Docker ni el servidor reales.

Spec: `/home/cesar/ai-worktrees/infra-contabo-desplegar/docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md`
(§4.5 «Firma, SBOM y canales», §4.3.2 «Smoke posdespliegue», §4.3.1 «Dónde corre cada cosa»).

Objetivo, en tres piezas:

- **(a) Firma.** `isla-desplegar` baja `ghcr.io/<repo>:<etiqueta>`, toma su digest, verifica con cosign (keyless) la
  firma y la atestación CycloneDX de `ghcr.io/<repo>@<digest>` y recién entonces le pone la etiqueta local
  `<slug>-app:<etiqueta>` que usa el compose (y comprueba que el compose levanta exactamente esa). Sin firma válida no
  se levanta nada. Solo saltan la verificación las islas con una **excepción de transición con vencimiento** en
  `islas_firma_saltar`; cada salto alerta y, vencida la fecha, la isla falla cerrado.
- **(b) Paso 3b.** Tras la ventana de `/readyz`, `docker compose exec -T <servicio> <cmd>` del campo opcional `smoke`
  de la isla; distinto de 0 = misma vuelta atrás que el paso 4. Deja `/var/lib/hefesto-estado/<slug>/smoke.json`.
- **(c) Canales.** Un timer (root) compara el último digest firmado del canal de cada isla con el desplegado y, si
  difieren, abre un PR en infra-contabo. Nunca despliega.

Todo lo de este plan se prototipó completo fuera del repo antes de escribirlo: los tests de cada tarea pasan contra
la implementación de referencia que aquí se entrega y fallan contra el árbol actual (rojo comprobado; los pocos que
ya pasan son invariantes que hoy se cumplen, y cada tarea dice cuáles).

## Diagnóstico

Verificado hoy en el worktree (`a318168`), con archivo:línea.

1. **`isla-desplegar` solo se configura por entorno.** `roles/islas/files/isla-desplegar:19-31` lee `ISLA_*` del
   entorno de quien lo invoca (el runbook las pasa a mano: `docs/runbook-isla-calify.md:126`). No existe ningún
   archivo de configuración por isla. Lo corre el usuario de la isla, nunca root (`:37`).
2. **Contradicción con la spec: `ISLA_SMOKE_CMD` no puede venir de `env`.** §4.3.2 habla de `$ISLA_SMOKE_CMD`, pero
   `roles/islas/tasks/validar.yml:40` rechaza toda clave `ISLA_*` en `isla.env`. **Salida:** campo opcional de la isla
   `smoke: {cmd, servicio?=app, compose?}` (el mismo que ya fijan los planes `desplegar-comando`, esquema `isla-v1`, y
   `desplegar-tablero-costo`), que el rol materializa en un archivo nuevo, `desplegar.json`, que `isla-desplegar` lee.
   El mismo archivo lleva `repo`, `canal` y `firma_saltar`: la isla no los puede cambiar (root:isla 0640, en
   `/var/lib/islas-preparado/<slug>/`, patrón de `roles/islas/tasks/isla.yml:167-173` y `:218-226`).
   **La ruta es fija y el archivo se comprueba antes de usarlo** (corrección del coordinador): si un proceso de la isla
   pudiera apuntar `isla-desplegar` a una conf suya que salte la firma, desplegaría una imagen sin firma. No hay
   variable de entorno que mueva la ruta en producción; se exige archivo regular, de root, sin escritura de grupo ni
   de otros, en carpeta de root; si no, `DESPLIEGUE_FALLIDO etapa=configuracion`. La ruta alternativa existe solo para
   los tests (`ISLA_DESPLEGAR_CONF_TEST` + `ISLA_DESPLEGAR_MODO_TEST=1`) y se rechaza siempre que el script corra
   desde `/usr/local`. Como un test no puede crear archivos de root, el dueño exigido también es ajustable solo en
   modo de test (`ISLA_DESPLEGAR_DUENO_TEST`); sin ella se exige uid 0, y así se escribe el test negativo.
3. **`build:` + `--ignore-buildable`.** `isla-desplegar:122` hace `pull --ignore-buildable` (las imágenes con `build:`
   no se bajan) y `:129` levanta con `--no-build`: hoy la imagen de la app se construye en la isla. **Salida:** no se
   toca el compose. Antes del pull del compose se baja la imagen firmada, se verifica por digest y se le pone la
   etiqueta local `<slug>-app:<etiqueta>`; `up --no-build` la encuentra y `pull --ignore-buildable` sigue bajando las
   demás. **Verificado en el scaffold** (`/home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen`):
   `docker-compose.endurecido.yml:42` y `docker-compose.prod.yml:31` nombran la imagen
   `${ISLA_SLUG}-app:${APP_REVISION:-local}`. **Y ahora se comprueba en cada despliegue** (objeción 3 de Copilot): con
   la firma exigida, del mismo `docker compose config --format json` del paso 0 (una sola llamada: `tests/isla-desplegar.bats:47`
   cuenta las líneas) se exige que cada servicio que se sondea (`ISLA_READYZ_SERVICIOS`) y el del smoke tengan
   `image` exactamente `<slug>-app:<etiqueta>`; si no, `etapa=configuracion` antes de bajar nada. Dos hallazgos de esa
   lectura, que no son de este carril: (i) ese compose **no tiene un servicio `app`** (son `api`, `backoffice`,
   `worker`, `scheduler`, `:192-256`): el `servicio: app` por omisión del smoke no existe ahí, así que el preset de
   `desplegar-comando` tiene que declarar `servicio: api` (con esta comprobación, un servicio inexistente falla antes
   del `up`, no después); (ii) el gateway es otra imagen construida en la isla
   (`${ISLA_SLUG}-gateway:${APP_REVISION:-local}`, `:124-127`) que `imagen.yml` no publica ni firma: con `--no-build`
   no existirá y, si se construye a mano, corre sin verificar.
4. **cosign no está en el repo ni en el Xeon.** Ningún rol lo instala (`grep -ri cosign roles/` vacío; solo lo nombra
   `docs/runbook-isla-calify.md:26`). **Salida:** el rol lo instala como binario oficial fijado por versión y sha256,
   igual que el runner (`roles/islas/tasks/main.yml:106-113`, `defaults/main.yml:124-127`). Versión `3.1.6` (última
   release de `sigstore/cosign` hoy) y sus sha256 leídos hoy de `cosign_checksums.txt` de esa release. Los tests usan
   un stub.
5. **Los 18 tests de `tests/isla-desplegar.bats` fijan la salida exacta.** Comparan `$output` completo
   (`:46`, `:97`; `run` mezcla stderr), exigen una sola línea ` pull ` en el log del stub (`:47`), el buzón vacío tras
   un despliegue bueno (`:109`) y cero llamadas a docker con entrada inválida (`:183`, `:194`). **Consecuencias:**
   (i) esas pruebas pasan a correr con un `desplegar.json` que salta la firma de forma explícita (son las islas que
   construyen en la isla); (ii) el salto no se imprime por stdout ni stderr; (iii) el salto **sí** deja una alerta en
   el buzón en cada despliegue (`ISLA_FIRMA_SALTADA`, pedida por el coordinador), lo que choca con las aserciones que
   comparan el buzón completo. **Salida, dicha tal cual:** en `tests/isla-desplegar.bats` cambian `setup()` y el
   ayudante `buzon()`, que pasa a filtrar las líneas `ISLA_FIRMA_SALTADA`; ninguna aserción cambia de texto, pero
   `[ -z "$(buzon)" ]` (`:109`) pasa a significar «sin alertas de despliegue». La alerta del salto se prueba aparte, en
   `isla-desplegar-firma.bats`. La alternativa (correr esos 18 tests con la firma verificada) rompe `:47`.
   (iv) `avisar` nombraba el archivo `<segundo>-<pid>.alerta` (`isla-desplegar:89`): dos alertas del mismo despliegue en
   el mismo segundo se pisarían (lo vi fallar en el prototipo); el nombre gana un contador. Además `tests/isla-calify.bats:221-222`
   exige la línea `compose_args=(--project-directory "$PROYECTO" --env-file "$ENV_FILE")` y ningún `cd` en el script,
   y `tests/islas-ghcr-runbook.bats:12` exige que el runbook siga diciendo «no se modifica isla-desplegar» (habla del
   login de GHCR): **el runbook no se toca**; la documentación va al README.
6. **El vigía filtra las etapas.** `roles/islas/files/islas-vigia:96` solo deja pasar
   `etapa=(config|secretos|pull|up|readyz)` y los tipos `ISLA_DESPLIEGUE_*`; lo demás sería `ISLA_BUZON_INVALIDO`.
   Hay que sumar las etapas `configuracion`, `firma`, `atestacion` y `smoke` y el tipo `ISLA_FIRMA_SALTADA`.
7. **Root nunca lee el home de una isla** (`roles/islas/tasks/isla.yml:1-3`) y lo desplegado vive ahí
   (`isla-desplegar:27`). El login de GHCR también es de la isla (`templates/isla-ghcr-login.service.j2:14-15`,
   `DOCKER_CONFIG=%h/.docker`). **Salida:** la medición del canal la hace un script que corre **como la isla**
   (`isla-canal`, llamado con `runuser`), y root (`islas-canales`) solo valida su salida y habla con GitHub.
8. **`/var/lib/hefesto-estado`.** Los otros carriles crean la carpeta raíz root 0755 y escriben como root. `smoke.json`
   lo escribe la isla. **Salida:** `/var/lib/hefesto-estado/<slug>` sigue siendo de root 0755 (la isla no puede
   plantar enlaces ni pisar `vencimientos.json` o `restauracion.json`) y el rol crea `smoke.json` vacío, de la isla;
   `isla-desplegar` lo reescribe en el sitio. El tablero ya trata un archivo vacío o a medio escribir como «inválido»
   y valida `detalle` contra `^[\p{L}\p{N} _.,:;=/()+%-]{0,200}$` y `medido_el` como ISO con zona: el formato de aquí
   cumple ambas (hay test).
9. **`gh` en el servidor** solo lo instala el rol `islas-hermes`
   (`roles/islas-hermes/tasks/herramientas.yml:41-80`, `/usr/local/bin/gh`, 2.101.0, verificado por sha256). El rol
   `islas` no lo reinstala: al encender el timer exige que exista.
10. **infra-contabo no tiene `develop`** (`git branch -r`: solo `origin/main` como rama larga). La base del PR es
    `main`, configurable (`islas_canales_base`).
11. **Islas reales:** portal, control y calify (`group_vars/contabo/vars.yml:58`, `:102`, `:150`); ninguna publica una
    imagen firmada. Sin excepción explícita su próximo despliegue fallaría cerrado. Van en `islas_firma_saltar`, como
    variable de primer nivel y no dentro de cada isla: así no cambia la forma de la isla (el esquema `isla-v1` de
    `desplegar-comando` ni `docs/islas-calify-ejemplo.yml`, que `tests/isla-calify.bats` compara con `vars.yml`).
    **La excepción no es permanente** (objeción 1 de Copilot: la spec exige no desplegar sin firma):
    `islas_firma_saltar` es un mapa `{<slug>: {hasta: "AAAA-MM-DD", motivo}}`; las tres islas entran con `hasta` = 30
    días después del commit; pasado `hasta`, `isla-desplegar` falla cerrado con
    `DESPLIEGUE_FALLIDO … etapa=firma motivo=excepcion_vencida`. Consecuencia que César tiene que conocer: si en 30
    días portal, control y calify no publican su imagen firmada, dejan de poder desplegarse hasta renovar la fecha en
    un PR.
12. **El archivo del PR no va bajo `islas/`.** `desplegar-comando` arma `islas_lista` desde `islas/*.yml` (quizá con
    `include_vars dir:`, que también carga `.json` y subcarpetas). El PR escribe `canales/<slug>.json` en la raíz.
13. **Entorno del Xeon:** los bats que renderizan con Ansible van con `PATH=/usr/bin:$PATH`; `yamllint` y
    `ansible-lint` por `uvx --from yamllint yamllint` y `uvx --from ansible-lint ansible-lint` (probados hoy contra el
    prototipo: `yamllint -s roles/islas` salida 0; `ansible-lint roles/islas` «Passed: 0 failure(s), 0 warning(s)»).
14. **Dependencia de integración (no es tarea de este carril): el lado scaffold ya existe.** Carril
    `scaffold-firma-imagen`, aprobado, en `/home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen` (commit `4fa6bda`).
    **La fuente del contrato es su `.github/workflows/imagen.yml`**, leído hoy: corre en `push` a `main` y `develop`
    (`:20`); `main` → `estable`, `develop` → `adelantado` (`:79-80`); imagen `ghcr.io/${GITHUB_REPOSITORY,,}` (`:83`);
    etiqueta OCI `org.opencontainers.image.revision=${GITHUB_SHA}` (`:93`); etiquetas `${GITHUB_SHA}` (40 hex) y
    `${CANAL}` (`:94-95`); `cosign sign` por digest (`:123`) y `cosign attest --type cyclonedx` (`:130`); las identidades
    de `:8-9` son las que exige este plan. Usa cosign `v3.1.3` (`:68`); aquí se instala `3.1.6`, misma serie. Hasta que
    ese carril esté fusionado y un repo de cliente publique con él, ninguna isla real pasa la verificación: es lo que
    cubre la excepción con vencimiento del punto 11. Este plan no modifica hefesto-scaffold.
15. **Crítica de Copilot** (`.superpowers/minimax/desplegar-firma-canales/critica-copilot.md`, 5 objeciones), resuelta
    así: (1) excepción con vencimiento, punto 11; (2) dependencia declarada, punto 14; (3) comprobación de la imagen
    del compose, punto 3; (4) `smoke.json.detalle` nunca pasa de 200 caracteres, prefijo incluido (los nombres entran
    enteros mientras quepan), con test del peor caso; (5) el timer de canales ya no da por hecho un PR porque exista
    la rama: busca un PR **abierto**; si no lo hay, reanuda archivo y PR, y `.propuesto` solo se escribe con el PR
    abierto confirmado, con test de fallo y reintento.
16. **Línea base hoy:** `bats tests/isla-desplegar.bats` 18 ok; `make shellcheck` 0; `make secretos` «no leaks found»;
    `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` 0 hallazgos.

### Contratos que fija este carril

- **Campos de la isla que lee** (todos opcionales): `canal` (`estable` | `adelantado`; `estable` por omisión),
  `smoke: {cmd, servicio, compose}` con `cmd` `^[A-Za-z0-9][A-Za-z0-9 _:./=-]{0,199}$` (la regex de `isla-v1`),
  `servicio` `^[a-z0-9][a-z0-9_-]{0,62}$` (`app`), `compose` lista de 1 a 5 nombres `^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$`
  (por omisión, los archivos del despliegue). `repo` ya existe.
- **Variable nueva** `islas_firma_saltar: {<slug>: {hasta: "AAAA-MM-DD", motivo: <5 a 120 caracteres>}}` (por omisión
  `{}`): excepción de transición, siempre con vencimiento.
- **`/var/lib/islas-preparado/<slug>/desplegar.json`** (root:isla 0640, sin secretos), una línea:
  `{"version":1,"slug","repo","canal","firma_saltar":false|{"hasta","motivo"},"smoke":null|{"cmd","servicio","compose":[…]}}`.
  Lo pueden leer el tablero y `--aplicar`/`--cortar` (como la isla) para correr el mismo smoke. `isla-desplegar` lo
  lee **solo** de esa ruta y solo si es archivo regular, de root, sin escritura de grupo ni de otros, en carpeta de
  root: el rol no puede dejarlo con otro dueño ni con más permisos que 0640.
- **Identidad de la firma:** `^https://github\.com/<cuenta>/<repo>/\.github/workflows/imagen\.yml@refs/heads/<rama>$`
  (`main` en `estable`, `develop` en `adelantado`; los `.` del repo escapados), emisor
  `https://token.actions.githubusercontent.com`. Imagen: `ghcr.io/<repo en minúsculas>`.
  **Fuente:** `.github/workflows/imagen.yml` de `scaffold-firma-imagen` (Diagnóstico 14), que ya publica firma keyless
  y atestación `cyclonedx` por digest, las etiquetas `<sha de 40 hex>` (inmutable) y `estable` / `adelantado`
  (móviles) y la etiqueta OCI `org.opencontainers.image.revision`. Es dependencia de integración, no tarea de aquí.
- **`isla-desplegar <etiqueta>`:** mismos códigos de salida (0, 1, 2, 3, 4). Etapas nuevas en la salida y en el buzón:
  `configuracion`, `firma`, `atestacion`, `smoke` (además de `pull` cuando la imagen no baja). `desplegar.json`
  ausente, que no es de fiar o sin la forma → `DESPLIEGUE_FALLIDO etiqueta=<e> etapa=configuracion` (sale 1, con aviso
  al buzón, sin llamar a docker). Con la firma exigida, un compose que no levanta `<slug>-app:<etiqueta>` en los
  servicios sondeados y en el del smoke → la misma `etapa=configuracion`. Excepción de firma vencida →
  `DESPLIEGUE_FALLIDO etiqueta=<e> etapa=firma motivo=excepcion_vencida` (sale 1; en el buzón, la línea normal
  `ISLA_DESPLIEGUE_FALLIDO … etapa=firma`). Alerta nueva en el buzón, una por despliegue que salta la firma:
  `ISLA_FIRMA_SALTADA etiqueta=<e> anterior=<a|-> etapa=firma` (el vigía la pasa al log de alertas con `isla=<slug>`).
  Variables nuevas, opcionales: `COSIGN_BIN` (`/usr/local/bin/cosign`), `ISLA_ESTADO_COMUN`
  (`/var/lib/hefesto-estado`), `ISLA_SMOKE_ESPERA` (`120` s). **Solo para tests:** `ISLA_DESPLEGAR_MODO_TEST=1`,
  `ISLA_DESPLEGAR_CONF_TEST` (ruta), `ISLA_DESPLEGAR_DUENO_TEST` (uid exigido) e `ISLA_DESPLEGAR_HOY_TEST` (fecha de
  «hoy» para probar el vencimiento); cualquiera de ellas sin el modo de test, o con el script bajo `/usr/local`, es un error de uso (sale 2). `ISLA_DESPLEGAR_CONF` no existe.
- **Estado de la isla** (`~/.local/state/isla-desplegar/`): `despliegue.json`
  `{"etiqueta","digest":"sha256:…"|"-","firma":"verificada"|"saltada","desplegado_el"}` (se escribe solo con
  `DESPLIEGUE_OK`) y `registro.log` (`<ISO> FIRMA_VERIFICADA|FIRMA_SALTADA|FIRMA_INVALIDA|ATESTACION_INVALIDA …`).
- **`/var/lib/hefesto-estado/<slug>/smoke.json`:** `{"fuente":"smoke","slug","ok","detalle","medido_el"}`;
  `detalle` = `etiqueta=<e> rc=<n>[ fallidos=<a,b>]`, **200 caracteres como máximo** (prefijo incluido; los nombres
  que no caben enteros se omiten); `medido_el` UTC `AAAA-MM-DDTHH:MM:SSZ`.
- **`isla-canal`** (como la isla, sin argumentos): stdout una línea
  `{"slug","canal","repo","digest","revision","desplegado"}`; 0 medido · 1 `CANAL_FALLO etapa=pull|firma|atestacion`
  (stderr) · 2 uso o configuración.
- **`islas-canales`** (root, sin argumentos): por isla `CANAL_AL_DIA`, `CANAL_YA_PROPUESTO`, `CANAL_PR_EXISTE`,
  `CANAL_PR_ABIERTO slug=<s> digest=<d> url=<u>` o `CANAL_FALLO slug=<s> etapa=medir|rama|archivo|pr`; al final
  `CANALES_OK n=<islas>` (0) o `CANALES_PROBLEMAS n=<fallos>` (1); 2 por uso o configuración.
- **Archivo del PR, `canales/<slug>.json` en infra-contabo:**
  `{"version":1,"slug","canal","repo","digest","revision":<sha40>|null,"propuesto_el"}`. Rama
  `canales/<slug>-<12 hex del digest>`. `<estado>/<slug>.propuesto` solo existe si hubo un PR abierto confirmado. Es la entrada que `--aplicar` puede leer para saber qué desplegar.
- **Secreto nuevo en sops:** `islas_canales_gh_token` (grano fino, solo infra-contabo, `contents` + `pull-requests`).
  El plan no lo crea ni lo lee: solo lo exige cuando `islas_canales_activo: true` (por omisión `false`).

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? **No.** Son pasos secuenciales dentro de scripts de bash que ya existen o que siguen
su misma forma (validar, ejecutar, avisar): no hay tres variantes concretas de un mismo algoritmo ni una familia de
objetos. La firma tiene dos caminos (verificar o saltar) y los canales dos valores que solo cambian una cadena
(`main`/`develop`); un Strategy o un Template Method añadirían indirección sin un tercer caso que la pague.

## Tarea 1: firma y atestación en `isla-desplegar` (paso 0b)

**Archivos**

- Crear `tests/stubs/isla-desplegar-cosign` (0755) y `tests/isla-desplegar-firma.bats`.
- Modificar `tests/stubs/isla-desplegar-docker`, `tests/isla-desplegar.bats` (solo `setup()` y el ayudante
  `buzon()`), `roles/islas/files/isla-desplegar` y `roles/islas/files/islas-vigia` (una línea).

**Contrato**

- **Ruta fija.** `CONF="/var/lib/islas-preparado/${usuario#isla-}/desplegar.json"`, sin `${VAR:-…}`. Si viene
  `ISLA_DESPLEGAR_CONF_TEST`, `ISLA_DESPLEGAR_DUENO_TEST` o `ISLA_DESPLEGAR_MODO_TEST`, se exige
  `ISLA_DESPLEGAR_MODO_TEST == 1` **y** que la ruta real del script (`readlink -f "${BASH_SOURCE[0]}"`) no empiece por
  `/usr/local/`; si no, `error: …` y sale 2 antes del candado. Solo entonces valen la ruta y el uid de test.
- **Comprobación antes de usarlo** (después del candado, antes de cualquier llamada a docker): archivo regular y no
  enlace; `stat -c %u` igual al dueño exigido (0 salvo en modo de test); modo sin los bits `022`; la carpeta con el
  mismo dueño. Si algo falla, o falta, o el contenido no tiene la forma: motivo por stderr, aviso al buzón y
  `DESPLIEGUE_FALLIDO etiqueta=<e> etapa=configuracion`, sale 1. Separador `|` al partir los campos (con tabulador,
  `read` junta los campos vacíos).
- **Excepción con vencimiento.** `firma_saltar` es `false` o `{"hasta":"AAAA-MM-DD","motivo":<texto>}`; un `true` a
  secas, sin fecha, sin motivo o con fecha imposible → `etapa=configuracion`. «Hoy» es `date -u +%F`
  (`ISLA_DESPLEGAR_HOY_TEST` solo en modo de test). Si `hoy > hasta`: `registro.log` gana
  `EXCEPCION_VENCIDA etiqueta=<e> isla=<slug> hasta=<f>`, aviso `ISLA_DESPLIEGUE_FALLIDO … etapa=firma` al buzón,
  `DESPLIEGUE_FALLIDO etiqueta=<e> etapa=firma motivo=excepcion_vencida`, sale 1 **sin llamar a docker**. Vigente
  (`hoy <= hasta`) → no baja ni verifica; `registro.log` gana `FIRMA_SALTADA etiqueta=<e> isla=<slug> hasta=<f>` y el
  buzón una alerta `ISLA_FIRMA_SALTADA … etapa=firma`, en **cada** despliegue (también si después falla el `up`).
- **El compose usa la etiqueta verificada.** Solo con la firma exigida: del `docker compose config --format json`
  que ya hace `secretos_faltan` (sin una segunda llamada), cada servicio de `ISLA_READYZ_SERVICIOS` y el del smoke
  (si hay) tiene que existir y tener `image == "<slug>-app:<etiqueta>"`. Si no: motivo por stderr (nombra los
  servicios, nunca la salida de `config`) y `etapa=configuracion`, antes del `docker pull` y del `up`. El stub de
  docker cambia `@APP_REVISION@` por la revisión pedida al imprimir `STUB_CONFIG`.
- `avisar` nombra el archivo `<segundo>-<pid>-<n>.alerta`: dos alertas del mismo despliegue no se pisan.
- `firma_saltar: false` → en este orden: `docker pull --quiet <imagen>:<etiqueta>`; `docker image inspect` para
  tomar de `RepoDigests` la referencia de **ese** repositorio (`<imagen>@sha256:<64 hex>`; cualquier otra se ignora);
  `cosign verify`; `cosign verify-attestation --type cyclonedx`; `docker tag <imagen>@<digest> <slug>-app:<etiqueta>`.
  Fallos: imagen que no baja, sin digest o sin poder etiquetar → `etapa=pull`; firma → `etapa=firma`; atestación →
  `etapa=atestacion`. Todos son `DESPLIEGUE_FALLIDO` (sale 1) con aviso al buzón y **sin** tocar lo que corre. Sin
  cosign instalado, falla cerrado en `etapa=firma`.
- Con `DESPLIEGUE_OK` se escribe `despliegue.json` (también cuando la etiqueta no cambia). En una vuelta atrás no.
- La línea `compose_args=(--project-directory "$PROYECTO" --env-file "$ENV_FILE")` no cambia y el script sigue sin `cd`.
- En esta tarea los campos de `smoke` solo se validan (los usa la tarea 2).

**Test (rojo primero).** Stub nuevo, `tests/stubs/isla-desplegar-cosign`:

```bash
#!/usr/bin/env bash
# Stub de cosign para tests/isla-desplegar-firma.bats e islas-canales.bats. Registra "cosign <args>" en STUB_LOG.
#   verify …              sale con STUB_COSIGN_VERIFY_RC (0)
#   verify-attestation …  sale con STUB_COSIGN_ATT_RC (0)
# Nunca habla con un registro ni con sigstore.
echo "cosign $*" >> "${STUB_LOG:?}"
case ${1:-} in
  verify) exit "${STUB_COSIGN_VERIFY_RC:-0}" ;;
  verify-attestation) exit "${STUB_COSIGN_ATT_RC:-0}" ;;
esac
exit 2
```

Cambio en `tests/stubs/isla-desplegar-docker` (compatible con lo que ya había):

```diff
--- a/tests/stubs/isla-desplegar-docker
+++ b/tests/stubs/isla-desplegar-docker
@@ -5,8 +5,28 @@
 #                      queda corriendo en $STUB_DIR/corriendo
 #   compose … exec …   la sonda de /readyz: sale con 22 (como curl -f) si la revisión corriendo está en
 #                      STUB_READYZ_FALLA y ya respondió bien STUB_READYZ_OK_ANTES veces (0 por omisión)
-#   compose … config … imprime el archivo STUB_CONFIG (JSON; nada si no está) y sale con STUB_CONFIG_RC (0)
+#   compose … config … imprime el archivo STUB_CONFIG (JSON; nada si no está) y sale con STUB_CONFIG_RC (0); el texto
+#                      @APP_REVISION@ del archivo sale como la revisión pedida (como interpola el compose real)
+#   compose … exec … <cmd que no es la sonda>   el smoke (paso 3b): imprime el archivo STUB_SMOKE_SALIDA (si está) y sale
+#                      con STUB_SMOKE_RC (0)
+# Fuera de compose (firma y canales):
+#   pull …             sale con STUB_IMG_PULL_RC (0)
+#   image inspect …    con RepoDigests en el formato imprime STUB_REPODIGESTS (una referencia por línea; nada si falta);
+#                      con Labels imprime STUB_REVISION
+#   tag …              sale con STUB_TAG_RC (0)
 echo "APP_REVISION=${APP_REVISION:-} docker $*" >> "${STUB_LOG:?}"
+case "${1:-} ${2:-}" in
+  "pull "*) exit "${STUB_IMG_PULL_RC:-0}" ;;
+  "tag "*) exit "${STUB_TAG_RC:-0}" ;;
+  "image inspect")
+    if [[ $* == *RepoDigests* ]]; then
+      [[ -z ${STUB_REPODIGESTS:-} ]] || printf '%s\n' "$STUB_REPODIGESTS"
+    elif [[ $* == *Labels* ]]; then
+      printf '%s\n' "${STUB_REVISION:-}"
+    fi
+    exit 0
+    ;;
+esac
 [[ ${1:-} == compose ]] || exit 0
 sub=""
 for a in "$@"; do
@@ -17,7 +37,7 @@
 case $sub in
   pull) exit "${STUB_PULL_RC:-0}" ;;
   config)
-    [[ -z ${STUB_CONFIG:-} ]] || cat -- "$STUB_CONFIG"
+    [[ -z ${STUB_CONFIG:-} ]] || sed "s|@APP_REVISION@|${APP_REVISION:-}|g" -- "$STUB_CONFIG"
     exit "${STUB_CONFIG_RC:-0}"
     ;;
   up)
@@ -25,6 +45,10 @@
     printf '%s\n' "${APP_REVISION:-}" > "${STUB_DIR:?}/corriendo"
     ;;
   exec)
+    if [[ " $* " != *" curl -fsS "* ]]; then
+      [[ -z ${STUB_SMOKE_SALIDA:-} ]] || cat -- "$STUB_SMOKE_SALIDA"
+      exit "${STUB_SMOKE_RC:-0}"
+    fi
     c=$(cat "${STUB_DIR:?}/corriendo" 2>/dev/null || true)
     if [[ -n $c && " ${STUB_READYZ_FALLA:-} " == *" $c "* ]]; then
       n=$(cat "$STUB_DIR/sondas-$c" 2>/dev/null || echo 0)
```

Cambio en `tests/isla-desplegar.bats` (`setup()` y el ayudante `buzon()`; ninguna aserción cambia de texto):

```diff
--- a/tests/isla-desplegar.bats
+++ b/tests/isla-desplegar.bats
@@ -19,6 +19,17 @@
   mkdir -p "$STUB_DIR" "$ISLA_PROYECTO_DIR" "$ISLA_BUZON"
   : > "$STUB_LOG"
   : > "$ISLA_ENV_FILE"
+  # desplegar.json (lo escribe el rol): estas pruebas son de las islas que aún construyen su imagen en la isla, con la
+  # firma saltada por una excepción vigente y sin smoke. La firma y el smoke se prueban en isla-desplegar-firma.bats y -smoke.
+  # La ruta de desplegar.json es fija en producción: solo el modo de test la cambia (y el dueño esperado, que en el
+  # servidor es root).
+  export ISLA_DESPLEGAR_MODO_TEST=1 ISLA_DESPLEGAR_CONF_TEST="$BATS_TEST_TMPDIR/conf/desplegar.json"
+  export ISLA_DESPLEGAR_DUENO_TEST="$(id -u)" ISLA_ESTADO_COMUN="$BATS_TEST_TMPDIR/hefesto-estado"
+  export COSIGN_BIN="$S/isla-desplegar-cosign"
+  mkdir -p "$BATS_TEST_TMPDIR/conf"
+  printf '%s\n' '{"version":1,"slug":"calify","repo":"buguenocesar92/calify-fit-api","canal":"estable","firma_saltar":{"hasta":"2099-12-31","motivo":"aun construye su imagen en la isla"},"smoke":null}' \
+    > "$ISLA_DESPLEGAR_CONF_TEST"
+  chmod 0644 "$ISLA_DESPLEGAR_CONF_TEST"
 }
 
 # --- plan isla-calify-2, tarea 2: los archivos de secretos del compose existen y no están vacíos antes de bajar nada ---
@@ -88,7 +99,9 @@
 
 # llamadas <subcomando>: las líneas del stub de ese subcomando de compose.
 llamadas() { grep -E "docker compose .* $1( |$)" "$STUB_LOG" || true; }
-buzon() { cat "$ISLA_BUZON"/*.alerta 2>/dev/null || true; }
+# El aviso del salto de firma (ISLA_FIRMA_SALTADA) se prueba en isla-desplegar-firma.bats: aquí buzon solo muestra las
+# alertas del despliegue.
+buzon() { cat "$ISLA_BUZON"/*.alerta 2>/dev/null | grep -v '^ISLA_FIRMA_SALTADA ' || true; }
 estado_previo() { mkdir -p "$ISLA_ESTADO_DIR"; printf '%s\n' "$1" > "$ISLA_ESTADO_DIR/actual"; }
 
 @test "primer despliegue: pull, up --wait --no-build con la etiqueta y /readyz de cada servicio en toda la ventana" {
```

`tests/isla-desplegar-firma.bats`, completo:

```bash
#!/usr/bin/env bats
# isla-desplegar, paso 0b (plan desplegar-firma-canales, tarea 1; spec desplegar §4.5): la imagen de la app se baja de
# GHCR por su etiqueta inmutable, se verifica por digest (firma keyless + atestación CycloneDX) y solo entonces recibe la
# etiqueta local <slug>-app:<etiqueta> que usa el compose. docker y cosign simulados (tests/stubs): nunca tocan GHCR ni
# sigstore. Mismo patrón que tests/isla-desplegar.bats.
bats_require_minimum_version 1.5.0
load ayudante

D="$RAIZ/roles/islas/files/isla-desplegar"
V="$RAIZ/roles/islas/files/islas-vigia"
S="$RAIZ/tests/stubs"
DIGEST="sha256:$(printf 'a%.0s' {1..64})"
# Una excepción de firma vigente (islas_firma_saltar): siempre con fecha de vencimiento y motivo.
EXCEPCION='{"hasta": "2026-12-29", "motivo": "aun construye su imagen en la isla"}'
IMAGEN="ghcr.io/buguenocesar92/calify-fit-api"
EMISOR="https://token.actions.githubusercontent.com"

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log" STUB_DIR="$BATS_TEST_TMPDIR/stub"
  export DOCKER_BIN="$S/isla-desplegar-docker" COSIGN_BIN="$S/isla-desplegar-cosign" SLEEP_BIN=true
  export ISLA_ENV_FILE="$BATS_TEST_TMPDIR/app.env" ISLA_PROYECTO_DIR="$BATS_TEST_TMPDIR/repo"
  export ISLA_ESTADO_DIR="$BATS_TEST_TMPDIR/estado" ISLA_BUZON="$BATS_TEST_TMPDIR/buzon/calify"
  export ISLA_COMPOSE_ARCHIVOS="docker-compose.endurecido.yml" ISLA_READYZ_SERVICIOS="api" ISLA_VENTANA=10 ISLA_INTERVALO=10
  export ISLA_DESPLEGAR_MODO_TEST=1 ISLA_DESPLEGAR_CONF_TEST="$BATS_TEST_TMPDIR/conf/desplegar.json"
  export ISLA_DESPLEGAR_DUENO_TEST="$(id -u)" ISLA_ESTADO_COMUN="$BATS_TEST_TMPDIR/hefesto-estado"
  export STUB_REPODIGESTS="$IMAGEN@$DIGEST" ISLA_DESPLEGAR_HOY_TEST=2026-11-29
  mkdir -p "$STUB_DIR" "$ISLA_PROYECTO_DIR" "$ISLA_BUZON" "$BATS_TEST_TMPDIR/conf"
  : > "$STUB_LOG"
  : > "$ISLA_ENV_FILE"
  conf '.'
  compose_con '{api: {image: "calify-app:@APP_REVISION@"}}'
}

# compose_con <servicios jq>: lo que devuelve `docker compose config --format json` (el stub pone la revisión pedida en
# @APP_REVISION@, como interpola el compose real ${ISLA_SLUG}-app:${APP_REVISION}).
compose_con() {
  jq -n "{name: \"calify\", services: $1}" > "$BATS_TEST_TMPDIR/config.json"
  export STUB_CONFIG="$BATS_TEST_TMPDIR/config.json"
}

# conf <filtro jq>: desplegar.json de una isla con imagen firmada (canal estable), modificado por el filtro.
conf() {
  jq -c "$1" <<<'{"version":1,"slug":"calify","repo":"buguenocesar92/Calify-Fit-API","canal":"estable","firma_saltar":false,"smoke":null}' \
    > "$ISLA_DESPLEGAR_CONF_TEST"
  chmod 0644 "$ISLA_DESPLEGAR_CONF_TEST"
}
buzon() { cat "$ISLA_BUZON"/*.alerta 2>/dev/null || true; }
linea() { grep -nF -- "$1" "$STUB_LOG" | head -n 1 | cut -d: -f1; }
estado_previo() { mkdir -p "$ISLA_ESTADO_DIR"; printf '%s\n' "$1" > "$ISLA_ESTADO_DIR/actual"; }

@test "firma: baja por etiqueta, verifica firma y atestación por digest contra main y etiqueta <slug>-app antes del up" {
  run "$D" abc1234
  [ "$status" -eq 0 ] || { echo "$output"; cat "$STUB_LOG"; false; }
  [ "$output" = "DESPLIEGUE_OK etiqueta=abc1234 anterior=-" ]
  local id='^https://github\.com/buguenocesar92/Calify-Fit-API/\.github/workflows/imagen\.yml@refs/heads/main$'
  # La imagen va en minúsculas (GHCR) y la identidad conserva el nombre del repo tal cual, con los puntos escapados.
  grep -qxF "APP_REVISION= docker pull --quiet $IMAGEN:abc1234" "$STUB_LOG"
  grep -qxF "cosign verify --certificate-identity-regexp $id --certificate-oidc-issuer $EMISOR $IMAGEN@$DIGEST" "$STUB_LOG"
  grep -qxF "cosign verify-attestation --type cyclonedx --certificate-identity-regexp $id --certificate-oidc-issuer $EMISOR $IMAGEN@$DIGEST" \
    "$STUB_LOG"
  grep -qxF "APP_REVISION= docker tag $IMAGEN@$DIGEST calify-app:abc1234" "$STUB_LOG"
  # Orden: pull de la imagen < verify < verify-attestation < tag < pull del compose < up.
  [ "$(linea 'docker pull --quiet')" -lt "$(linea 'cosign verify --')" ]
  [ "$(linea 'cosign verify --')" -lt "$(linea 'cosign verify-attestation')" ]
  [ "$(linea 'cosign verify-attestation')" -lt "$(linea 'docker tag ')" ]
  [ "$(linea 'docker tag ')" -lt "$(linea ' pull --ignore-buildable --quiet')" ]
  [ "$(linea ' pull --ignore-buildable --quiet')" -lt "$(linea ' up -d --wait')" ]
  # Estado y bitácora: qué digest quedó corriendo y que la firma se verificó.
  [ "$(jq -r '[.etiqueta, .digest, .firma] | join(" ")' "$ISLA_ESTADO_DIR/despliegue.json")" = "abc1234 $DIGEST verificada" ]
  jq -e '.desplegado_el | test("^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$")' "$ISLA_ESTADO_DIR/despliegue.json"
  grep -qE "^[0-9T:Z-]+ FIRMA_VERIFICADA etiqueta=abc1234 digest=$DIGEST canal=estable$" "$ISLA_ESTADO_DIR/registro.log"
  [ -z "$(buzon)" ]
}

@test "firma: el canal adelantado exige la identidad de refs/heads/develop y un repo con punto la lleva escapada" {
  conf '.canal = "adelantado" | .repo = "buguenocesar92/mi.app"'
  export STUB_REPODIGESTS="ghcr.io/buguenocesar92/mi.app@$DIGEST"
  run "$D" abc1234
  [ "$status" -eq 0 ] || { echo "$output"; cat "$STUB_LOG"; false; }
  grep -qF -- '--certificate-identity-regexp ^https://github\.com/buguenocesar92/mi\.app/\.github/workflows/imagen\.yml@refs/heads/develop$ ' \
    "$STUB_LOG"
  [ "$(grep -c 'refs/heads/main' "$STUB_LOG")" -eq 0 ]
}

@test "firma inválida: DESPLIEGUE_FALLIDO etapa=firma, sin atestación, etiqueta local, pull del compose ni up" {
  estado_previo v1
  STUB_COSIGN_VERIFY_RC=1 run "$D" abc1234
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=abc1234 etapa=firma" ]
  [ "$(grep -c 'verify-attestation\|docker tag \|docker compose .* pull \|docker compose .* up ' "$STUB_LOG")" -eq 0 ]
  [ "$(buzon)" = "ISLA_DESPLIEGUE_FALLIDO etiqueta=abc1234 anterior=v1 etapa=firma" ]
  grep -q " FIRMA_INVALIDA etiqueta=abc1234 digest=$DIGEST$" "$ISLA_ESTADO_DIR/registro.log"
  # Lo que corría sigue siendo lo desplegado.
  [ "$(cat "$ISLA_ESTADO_DIR/actual")" = v1 ]
  [ ! -e "$ISLA_ESTADO_DIR/despliegue.json" ]
}

@test "atestación del SBOM inválida: DESPLIEGUE_FALLIDO etapa=atestacion y no se levanta nada" {
  STUB_COSIGN_ATT_RC=1 run "$D" abc1234
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=abc1234 etapa=atestacion" ]
  [ "$(grep -c 'docker tag \|docker compose .* up ' "$STUB_LOG")" -eq 0 ]
  [ "$(buzon)" = "ISLA_DESPLIEGUE_FALLIDO etiqueta=abc1234 anterior=- etapa=atestacion" ]
  grep -q " ATESTACION_INVALIDA etiqueta=abc1234 digest=$DIGEST$" "$ISLA_ESTADO_DIR/registro.log"
}

@test "la imagen no baja, no trae digest de ese repo o no se puede etiquetar: etapa=pull sin llamar al up" {
  STUB_IMG_PULL_RC=1 run "$D" abc1234
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=abc1234 etapa=pull" ]
  [ "$(grep -c '^cosign ' "$STUB_LOG")" -eq 0 ]
  # Un digest de OTRO repositorio, o algo que no es un digest, no se verifica ni se usa.
  local malo
  for malo in "ghcr.io/otro/repo@$DIGEST" "$IMAGEN@sha256:corto" "$IMAGEN:abc1234" ""; do
    : > "$STUB_LOG"
    STUB_REPODIGESTS="$malo" run "$D" abc1234
    [ "$status" -eq 1 ] || { echo "pasó: $malo"; false; }
    [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=abc1234 etapa=pull" ]
    [ "$(grep -c '^cosign \|docker tag \|docker compose .* up ' "$STUB_LOG")" -eq 0 ]
  done
  : > "$STUB_LOG"
  STUB_TAG_RC=1 run "$D" abc1234
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=abc1234 etapa=pull" ]
  [ "$(grep -c 'docker compose .* up ' "$STUB_LOG")" -eq 0 ]
}

@test "de varios digests toma el del repositorio de la isla" {
  export STUB_REPODIGESTS="ghcr.io/otro/repo@sha256:$(printf 'b%.0s' {1..64})
$IMAGEN@$DIGEST"
  run "$D" abc1234
  [ "$status" -eq 0 ]
  grep -qF " $IMAGEN@$DIGEST" "$STUB_LOG"
  [ "$(grep -c 'ghcr.io/otro/repo' "$STUB_LOG")" -eq 0 ]
}

@test "firma_saltar: no baja ni verifica la imagen, y el salto queda en la bitácora, en el estado y como alerta" {
  conf ".firma_saltar = $EXCEPCION"
  run "$D" v1
  [ "$status" -eq 0 ]
  [ "$output" = "DESPLIEGUE_OK etiqueta=v1 anterior=-" ]
  [ "$(grep -c '^cosign \|docker pull \|docker tag ' "$STUB_LOG")" -eq 0 ]
  grep -qE '^[0-9T:Z-]+ FIRMA_SALTADA etiqueta=v1 isla=calify hasta=2026-12-29$' "$ISLA_ESTADO_DIR/registro.log"
  [ "$(jq -r '[.etiqueta, .digest, .firma] | join(" ")' "$ISLA_ESTADO_DIR/despliegue.json")" = "v1 - saltada" ]
  # Nunca en silencio: una alerta por el buzón en CADA despliegue que salta la firma, también si después falla.
  [ "$(buzon)" = "ISLA_FIRMA_SALTADA etiqueta=v1 anterior=- etapa=firma" ]
  rm -f "$ISLA_BUZON"/*.alerta
  STUB_UP_FALLA=v2 run "$D" v2
  [ "$status" -eq 1 ]
  [ "$(buzon | sort)" = "ISLA_DESPLIEGUE_REVERTIDO etiqueta=v2 anterior=v1 etapa=up
ISLA_FIRMA_SALTADA etiqueta=v2 anterior=v1 etapa=firma" ]
}

@test "excepción de firma: vale hasta su fecha (inclusive); vencida, falla cerrado con motivo=excepcion_vencida" {
  conf ".firma_saltar = $EXCEPCION"
  estado_previo v1
  ISLA_DESPLEGAR_HOY_TEST=2026-12-29 run "$D" v2
  [ "$status" -eq 0 ]
  [ "$output" = "DESPLIEGUE_OK etiqueta=v2 anterior=v1" ]
  [ "$(buzon)" = "ISLA_FIRMA_SALTADA etiqueta=v2 anterior=v1 etapa=firma" ]
  rm -f "$ISLA_BUZON"/*.alerta
  : > "$STUB_LOG"
  ISLA_DESPLEGAR_HOY_TEST=2026-12-30 run "$D" v3
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=v3 etapa=firma motivo=excepcion_vencida" ]
  # Vencida no se salta NI se despliega: ninguna llamada a docker o cosign, y lo que corría sigue.
  [ ! -s "$STUB_LOG" ]
  [ "$(buzon)" = "ISLA_DESPLIEGUE_FALLIDO etiqueta=v3 anterior=v2 etapa=firma" ]
  grep -qE ' EXCEPCION_VENCIDA etiqueta=v3 isla=calify hasta=2026-12-29$' "$ISLA_ESTADO_DIR/registro.log"
  [ "$(cat "$ISLA_ESTADO_DIR/actual")" = v2 ]
  # Años después sigue vencida (comparación de fechas, no de texto suelto).
  ISLA_DESPLEGAR_HOY_TEST=2027-01-01 run "$D" v3
  [ "$status" -eq 1 ]
  # Sin la variable de test manda el reloj: una excepción con fecha ya pasada está vencida hoy.
  conf '.firma_saltar = {"hasta": "2020-01-01", "motivo": "vencida hace tiempo"}'
  ISLA_DESPLEGAR_HOY_TEST='' run "$D" v3
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=v3 etapa=firma motivo=excepcion_vencida" ]
}

@test "excepción de firma mal formada (true a secas, sin fecha, sin motivo, fecha imposible): etapa=configuracion" {
  local f
  for f in 'true' '"si"' 'null' '{}' '{"hasta": "2026-12-29"}' '{"motivo": "sin fecha"}' \
    '{"hasta": "mañana", "motivo": "x"}' '{"hasta": "2026-13-01", "motivo": "x"}' '{"hasta": "2026-12-32", "motivo": "x"}' \
    '{"hasta": "29-12-2026", "motivo": "x"}' '{"hasta": 20261229, "motivo": "x"}' '{"hasta": "2026-12-29", "motivo": 5}' \
    '["2026-12-29"]'; do
    conf ".firma_saltar = $f"
    run "$D" v1
    falla_configuracion v1 || { echo "pasó: $f"; false; }
  done
}

@test "el compose tiene que usar la etiqueta verificada: <slug>-app:<etiqueta> exacta en cada servicio que se sondea" {
  export ISLA_READYZ_SERVICIOS="api backoffice"
  compose_con '{api: {image: "calify-app:@APP_REVISION@"}, backoffice: {image: "calify-app:@APP_REVISION@"}, db: {image: "mariadb:11"}}'
  run "$D" abc1234
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # Una sola llamada a config (la misma del paso 0), antes de bajar o verificar nada.
  [ "$(grep -c ' config --format json$' "$STUB_LOG")" -eq 1 ]
  local malo
  for malo in \
    '{api: {image: "calify-app:@APP_REVISION@"}, backoffice: {image: "calify-app:otra"}}' \
    '{api: {image: "calify-app:@APP_REVISION@"}, backoffice: {image: "calify-app:@APP_REVISION@-x"}}' \
    '{api: {image: "otra-app:@APP_REVISION@"}, backoffice: {image: "calify-app:@APP_REVISION@"}}' \
    '{api: {image: "ghcr.io/buguenocesar92/calify-fit-api:@APP_REVISION@"}, backoffice: {image: "calify-app:@APP_REVISION@"}}' \
    '{api: {image: "calify-app:@APP_REVISION@"}, backoffice: {build: {context: "."}}}' \
    '{api: {image: "calify-app:@APP_REVISION@"}}' \
    '{}'; do
    : > "$STUB_LOG"
    rm -f "$ISLA_BUZON"/*.alerta
    compose_con "$malo"
    run "$D" abc1234
    [ "$status" -eq 1 ] || { echo "pasó: $malo"; false; }
    [ "${lines[-1]}" = "DESPLIEGUE_FALLIDO etiqueta=abc1234 etapa=configuracion" ] || { echo "$malo: $output"; false; }
    # Antes del up y antes de bajar o verificar nada.
    [ "$(grep -c 'docker pull \|^cosign \|docker tag \|docker compose .* up \|docker compose .* pull ' "$STUB_LOG")" -eq 0 ]
    # (anterior=abc1234: el primer despliegue de este test dejó esa etiqueta corriendo, y sigue siendo la actual.)
    [ "$(buzon)" = "ISLA_DESPLIEGUE_FALLIDO etiqueta=abc1234 anterior=abc1234 etapa=configuracion" ]
  done
  [ "$(cat "$ISLA_ESTADO_DIR/actual")" = abc1234 ]
}

@test "el servicio del smoke también tiene que usar la etiqueta verificada; con la excepción vigente no se exige" {
  conf '.smoke = {"cmd": "php artisan smoke", "servicio": "worker"}'
  compose_con '{api: {image: "calify-app:@APP_REVISION@"}, worker: {image: "calify-app:vieja"}}'
  run "$D" abc1234
  [ "$status" -eq 1 ]
  [ "${lines[-1]}" = "DESPLIEGUE_FALLIDO etiqueta=abc1234 etapa=configuracion" ]
  [[ "$output" == *"worker"* ]]
  # Una isla con la excepción vigente construye su imagen como quiera: no hay etiqueta verificada que comparar.
  conf ".firma_saltar = $EXCEPCION"
  compose_con '{api: {image: "lo-que-sea:latest"}}'
  run "$D" v1
  [ "$status" -eq 0 ]
}

@test "con la firma verificada no hay alerta de salto" {
  run "$D" abc1234
  [ "$status" -eq 0 ]
  [ "$(grep -rc FIRMA_SALTADA "$ISLA_BUZON" "$ISLA_ESTADO_DIR" | grep -vc ':0$')" -eq 0 ]
}

@test "sin cosign instalado la firma falla cerrada (etapa=firma), nunca se da por buena" {
  COSIGN_BIN="$BATS_TEST_TMPDIR/no-existe" run "$D" abc1234
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=abc1234 etapa=firma" ]
  [ "$(grep -c 'docker compose .* up ' "$STUB_LOG")" -eq 0 ]
}

# falla_configuracion <etiqueta>: el despliegue falló cerrado por desplegar.json, sin llamar a docker ni a cosign.
falla_configuracion() {
  [ "$status" -eq 1 ] || { echo "status=$status $output"; return 1; }
  [ "${lines[-1]}" = "DESPLIEGUE_FALLIDO etiqueta=$1 etapa=configuracion" ] || { echo "$output"; return 1; }
  [ ! -s "$STUB_LOG" ]
}

@test "desplegar.json que no es de root falla cerrado: aunque diga firma_saltar, no se despliega" {
  conf ".firma_saltar = $EXCEPCION"
  # Sin ISLA_DESPLEGAR_DUENO_TEST el dueño exigido es root (uid 0), como en el servidor: este archivo es del usuario
  # que corre los tests, es decir, lo pudo escribir «la isla».
  [ "$(id -u)" -ne 0 ]
  ISLA_DESPLEGAR_DUENO_TEST='' run "$D" v1
  falla_configuracion v1
  [ "$(buzon)" = "ISLA_DESPLIEGUE_FALLIDO etiqueta=v1 anterior=- etapa=configuracion" ]
  [ ! -e "$ISLA_ESTADO_DIR/actual" ]
  [ ! -e "$ISLA_ESTADO_DIR/despliegue.json" ]
  # Otro dueño cualquiera tampoco vale.
  ISLA_DESPLEGAR_DUENO_TEST=$(($(id -u) + 1)) run "$D" v1
  falla_configuracion v1
}

@test "desplegar.json escribible por grupo u otros (0666, 0664, 0646), enlace o carpeta ajena: falla cerrado" {
  local modo
  conf ".firma_saltar = $EXCEPCION"
  for modo in 0666 0664 0646 0660 0602; do
    chmod "$modo" "$ISLA_DESPLEGAR_CONF_TEST"
    run "$D" v1
    falla_configuracion v1 || { echo "pasó: $modo"; false; }
  done
  # Los modos que deja el rol (0640) y más cerrados sí valen.
  for modo in 0640 0600 0444; do
    chmod "$modo" "$ISLA_DESPLEGAR_CONF_TEST"
    run "$D" v1
    [ "$status" -eq 0 ] || { echo "no pasó: $modo"; false; }
  done
  : > "$STUB_LOG"
  # Un enlace a un archivo bueno no es un archivo regular.
  mv "$ISLA_DESPLEGAR_CONF_TEST" "$BATS_TEST_TMPDIR/conf/real.json"
  chmod 0644 "$BATS_TEST_TMPDIR/conf/real.json"
  ln -s "$BATS_TEST_TMPDIR/conf/real.json" "$ISLA_DESPLEGAR_CONF_TEST"
  run "$D" v1
  falla_configuracion v1
}

@test "la ruta de desplegar.json no se mueve por entorno fuera del modo de test" {
  # El nombre viejo (ISLA_DESPLEGAR_CONF) no existe: apuntarlo a una conf que salta la firma no cambia nada.
  jq -cn '{version: 1, slug: "calify", repo: "buguenocesar92/Calify-Fit-API", canal: "estable",
    firma_saltar: {hasta: "2099-12-31", motivo: "conf plantada por la isla"}, smoke: null}' \
    > "$BATS_TEST_TMPDIR/conf/falsa.json"
  chmod 0644 "$BATS_TEST_TMPDIR/conf/falsa.json"
  ISLA_DESPLEGAR_CONF="$BATS_TEST_TMPDIR/conf/falsa.json" run "$D" abc1234
  [ "$status" -eq 0 ]
  grep -q '^cosign verify ' "$STUB_LOG"
  [ ! -e "$ISLA_BUZON"/*.alerta ]
  # Las variables de test sin el modo de test (o con otro valor) se rechazan: sale 2 sin tocar nada.
  : > "$STUB_LOG"
  ISLA_DESPLEGAR_MODO_TEST='' run "$D" v1
  [ "$status" -eq 2 ]
  ISLA_DESPLEGAR_MODO_TEST=0 run "$D" v1
  [ "$status" -eq 2 ]
  ISLA_DESPLEGAR_MODO_TEST=1 ISLA_DESPLEGAR_DUENO_TEST=root run "$D" v1
  [ "$status" -eq 2 ]
  ISLA_DESPLEGAR_MODO_TEST=1 ISLA_DESPLEGAR_HOY_TEST=ayer run "$D" v1
  [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
  # Y el modo de test nunca vale para la copia instalada: la guarda mira la ruta real del script.
  grep -qF '$yo != /usr/local/*' "$D"
  grep -qxF 'CONF="/var/lib/islas-preparado/${usuario#isla-}/desplegar.json"' "$D"
  [ "$(grep -c 'ISLA_DESPLEGAR_CONF:-\|{ISLA_DESPLEGAR_CONF}' "$D")" -eq 0 ]
}

@test "desplegar.json ausente o fuera de forma: DESPLIEGUE_FALLIDO etapa=configuracion sin llamar a docker ni a cosign" {
  local f
  rm -f "$ISLA_DESPLEGAR_CONF_TEST"
  run "$D" v1
  falla_configuracion v1
  for f in '.version = 2' 'del(.firma_saltar)' '.canal = "beta"' '.slug = "Calify"' \
    '.repo = "sin-barra"' '.repo = "a/b;id"' '.firma_saltar = true' '.slug = "x|y"' '.smoke = {"cmd": "php artisan smoke; id"}' \
    '.smoke = {"cmd": "$(id)"}' '.smoke = {"cmd": "php artisan smoke", "servicio": "App x"}' \
    '.smoke = {"cmd": "php artisan smoke", "compose": ["../x.yml"]}'; do
    conf "$f"
    run "$D" v1
    falla_configuracion v1 || { echo "pasó: $f"; false; }
  done
  printf 'no es json\n' > "$ISLA_DESPLEGAR_CONF_TEST"
  run "$D" v1
  falla_configuracion v1
}

@test "vuelta atrás tras una firma buena: el estado sigue describiendo la etiqueta anterior" {
  estado_previo v1
  mkdir -p "$ISLA_ESTADO_DIR"
  printf '%s\n' '{"etiqueta":"v1","digest":"-","firma":"saltada","desplegado_el":"2026-11-01T00:00:00Z"}' \
    > "$ISLA_ESTADO_DIR/despliegue.json"
  STUB_UP_FALLA=abc1234 run "$D" abc1234
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_REVERTIDO etiqueta=abc1234 anterior=v1 etapa=up" ]
  [ "$(jq -r .etiqueta "$ISLA_ESTADO_DIR/despliegue.json")" = v1 ]
}

@test "islas-vigia: las etapas firma, atestacion, smoke y configuracion y el aviso ISLA_FIRMA_SALTADA pasan al log" {
  export LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log" ESTADO_ALERTAS="$BATS_TEST_TMPDIR/estado-alertas"
  export ALERTAS_LIB="$RAIZ/roles/alertas/files/alertas.sh" LOGGER_BIN=true
  export ISLAS_CONF="$BATS_TEST_TMPDIR/islas.conf" ISLAS_ESCUCHA=172.31.251.1 ISLAS_RED=islas ISLAS_BORDE=vps-ingress
  export DOCKER_BIN="$S/islas-docker" SS_BIN="$S/islas-ss" STUB_SS="$BATS_TEST_TMPDIR/ss.txt"
  export STUB_RED_CONTENEDORES="vps-ingress " ISLAS_BUZON="$BATS_TEST_TMPDIR/buzon-vigia"
  mkdir -p "$ESTADO_ALERTAS" "$ISLAS_BUZON/calify"
  : > "$LOG_ALERTAS"
  printf 'calify 2110 18010 18011\n' > "$ISLAS_CONF"
  : > "$STUB_SS"
  local e n=0
  for e in firma atestacion smoke; do
    n=$((n + 1))
    echo "ISLA_DESPLIEGUE_FALLIDO etiqueta=abc1234 anterior=v1 etapa=$e" > "$ISLAS_BUZON/calify/1-$n.alerta"
  done
  echo 'ISLA_DESPLIEGUE_REVERTIDO etiqueta=abc1234 anterior=v1 etapa=smoke' > "$ISLAS_BUZON/calify/1-9.alerta"
  echo 'ISLA_DESPLIEGUE_FALLIDO etiqueta=abc1234 anterior=v1 etapa=configuracion' > "$ISLAS_BUZON/calify/2-1.alerta"
  echo 'ISLA_FIRMA_SALTADA etiqueta=v9 anterior=- etapa=firma' > "$ISLAS_BUZON/calify/2-2.alerta"
  run "$V"
  grep -q ' ISLA_DESPLIEGUE_FALLIDO isla=calify etiqueta=abc1234 anterior=v1 etapa=configuracion$' "$LOG_ALERTAS"
  grep -q ' ISLA_FIRMA_SALTADA isla=calify etiqueta=v9 anterior=- etapa=firma$' "$LOG_ALERTAS"
  [ "$(grep -c ' ISLA_DESPLIEGUE_FALLIDO isla=calify etiqueta=abc1234 anterior=v1 etapa=\(firma\|atestacion\|smoke\)$' "$LOG_ALERTAS")" -eq 3 ]
  grep -q ' ISLA_DESPLIEGUE_REVERTIDO isla=calify etiqueta=abc1234 anterior=v1 etapa=smoke$' "$LOG_ALERTAS"
  [ "$(grep -c ISLA_BUZON_INVALIDO "$LOG_ALERTAS")" -eq 0 ]
}
```

**Implementación de referencia.** `roles/islas/files/islas-vigia`:

```diff
--- a/roles/islas/files/islas-vigia
+++ b/roles/islas/files/islas-vigia
@@ -93,7 +93,7 @@
 #    slug que manda la CARPETA (no el archivo), solo si la línea tiene la forma exacta, y lo borra. Nunca sigue enlaces
 #    ni lee más de 300 bytes, con tope de 20 archivos por isla y pasada; timeout: un FIFO no cuelga al vigía.
 BUZON="${ISLAS_BUZON:-/var/lib/islas-buzon}"
-re_buzon='^(ISLA_DESPLIEGUE_(FALLIDO|REVERTIDO|REVERSION_FALLIDA)) etiqueta=([A-Za-z0-9][A-Za-z0-9_.-]{0,127}) anterior=([A-Za-z0-9][A-Za-z0-9_.-]{0,127}|-) etapa=(config|secretos|pull|up|readyz)$'
+re_buzon='^(ISLA_DESPLIEGUE_(FALLIDO|REVERTIDO|REVERSION_FALLIDA)|ISLA_FIRMA_SALTADA) etiqueta=([A-Za-z0-9][A-Za-z0-9_.-]{0,127}) anterior=([A-Za-z0-9][A-Za-z0-9_.-]{0,127}|-) etapa=(config|configuracion|secretos|pull|firma|atestacion|up|readyz|smoke)$'
 for s in "${slug_de[@]}"; do
   d="$BUZON/$s"
   [[ -d $d && ! -L $d ]] || continue
```

`roles/islas/files/isla-desplegar` (diff contra el archivo actual; aplícalo a mano si los números no calzan):

```diff
--- a/roles/islas/files/isla-desplegar
+++ b/roles/islas/files/isla-desplegar
@@ -3,6 +3,16 @@
 # Lo corre el USUARIO de la isla (nunca root) contra su dockerd rootless; docs/runbook-isla-calify.md.
 #   0. cada archivo de `secrets:` del compose existe y no está vacío (si no: DESPLIEGUE_FALLIDO etapa=secretos con los
 #      nombres consumidor/archivo, nunca valores); nada se baja ni se levanta
+#   0b. firma (spec desplegar §4.5): baja ghcr.io/<repo>:<etiqueta>, toma su digest, `cosign verify` keyless contra el
+#      workflow imagen.yml del repo (refs/heads/main en el canal estable, develop en el adelantado) y `cosign
+#      verify-attestation --type cyclonedx` del SBOM; recién entonces la etiqueta local <slug>-app:<etiqueta> que usa el
+#      compose (build: + --no-build). Sin firma o sin atestación válidas no se levanta nada (etapa=firma|atestacion).
+#      Solo se salta con firma_saltar={hasta, motivo} en desplegar.json (lo escribe el rol desde islas_firma_saltar):
+#      una excepción de transición con vencimiento; pasada la fecha, DESPLIEGUE_FALLIDO etapa=firma
+#      motivo=excepcion_vencida. Con la firma exigida, el compose tiene que usar <slug>-app:<etiqueta>. El salto
+#      queda en registro.log, en despliegue.json y como alerta ISLA_FIRMA_SALTADA en el buzón. desplegar.json se lee
+#      SOLO de /var/lib/islas-preparado/<slug>/ y solo si es de root y nadie más lo puede escribir; si no,
+#      DESPLIEGUE_FALLIDO etapa=configuracion.
 #   1. pull de las imágenes de esa etiqueta inmutable (las que se construyen en la isla se saltan: --ignore-buildable)
 #   2. up -d --wait --no-build con APP_REVISION=<etiqueta> (el compose de la app etiqueta sus imágenes con ella)
 #   3. /readyz de cada servicio de ISLA_READYZ_SERVICIOS durante ISLA_VENTANA segundos, cada ISLA_INTERVALO
@@ -27,6 +37,25 @@
 ESTADO="${ISLA_ESTADO_DIR:-$HOME/.local/state/isla-desplegar}"
 usuario=$(id -un)
 BUZON="${ISLA_BUZON:-/var/lib/islas-buzon/${usuario#isla-}}"
+# desplegar.json lo escribe el rol (root:isla 0640): la isla lo lee y no lo puede cambiar. La ruta es FIJA: ninguna
+# variable de entorno la mueve en producción (un proceso de la isla no puede apuntar a una conf suya con firma_saltar).
+# Solo los tests la cambian, con ISLA_DESPLEGAR_MODO_TEST=1 y nunca desde la copia instalada bajo /usr/local.
+CONF="/var/lib/islas-preparado/${usuario#isla-}/desplegar.json"
+CONF_DUENO=0
+HOY=$(date -u +%F)
+if [[ -n ${ISLA_DESPLEGAR_CONF_TEST:-} || -n ${ISLA_DESPLEGAR_DUENO_TEST:-} || -n ${ISLA_DESPLEGAR_MODO_TEST:-} ||
+  -n ${ISLA_DESPLEGAR_HOY_TEST:-} ]]; then
+  yo=$(readlink -f -- "${BASH_SOURCE[0]}") || yo=/usr/local/desconocido
+  [[ ${ISLA_DESPLEGAR_MODO_TEST:-} == 1 && $yo != /usr/local/* ]] ||
+    error "ISLA_DESPLEGAR_*_TEST son solo para los tests: la copia instalada lee solo $CONF"
+  CONF="${ISLA_DESPLEGAR_CONF_TEST:-$CONF}"
+  CONF_DUENO="${ISLA_DESPLEGAR_DUENO_TEST:-0}"
+  HOY="${ISLA_DESPLEGAR_HOY_TEST:-$HOY}"
+  [[ $CONF_DUENO =~ ^[0-9]{1,10}$ ]] || error "ISLA_DESPLEGAR_DUENO_TEST tiene que ser un uid"
+  [[ $HOY =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}$ ]] || error "ISLA_DESPLEGAR_HOY_TEST tiene que ser AAAA-MM-DD"
+fi
+COSIGN="${COSIGN_BIN:-/usr/local/bin/cosign}"
+EMISOR=https://token.actions.githubusercontent.com
 read -r -a ARCHIVOS <<<"${ISLA_COMPOSE_ARCHIVOS:-docker-compose.endurecido.yml}"
 read -r -a SERVICIOS <<<"${ISLA_READYZ_SERVICIOS:-api}"
 
@@ -82,11 +111,15 @@
 }
 
 # avisar <TIPO> <etapa>: una línea en el buzón de la isla (archivo nuevo y movido de una vez: el vigía nunca lee uno a
-# medio escribir). Si no se puede, lo dice por stderr y sigue.
+# medio escribir). Si no se puede, lo dice por stderr y sigue. El contador va en el nombre: un despliegue puede dejar
+# dos alertas en el mismo segundo (el salto de firma y un fallo) y la segunda no puede pisar a la primera.
+avisos=0
 avisar() {
   local linea="$1 etiqueta=$etiqueta anterior=${anterior:--} etapa=$2" tmp
   tmp="$BUZON/.$$.tmp"
-  if printf '%s\n' "$linea" > "$tmp" 2>/dev/null && mv -f -- "$tmp" "$BUZON/$(date +%s)-$$.alerta" 2>/dev/null; then
+  avisos=$((avisos + 1))
+  if printf '%s\n' "$linea" > "$tmp" 2>/dev/null &&
+    mv -f -- "$tmp" "$BUZON/$(date +%s)-$$-$avisos.alerta" 2>/dev/null; then
     return 0
   fi
   printf 'aviso: no se pudo dejar la alerta en %s: %s\n' "$BUZON" "$linea" >&2
@@ -95,30 +128,147 @@
 # guardar <archivo> <valor>: reemplazo atómico del estado.
 guardar() { printf '%s\n' "$2" > "$ESTADO/$1.tmp" && mv -f -- "$ESTADO/$1.tmp" "$ESTADO/$1"; }
 
+ahora() { date -u +%Y-%m-%dT%H:%M:%SZ; }
+
+# registrar <línea>: bitácora de la isla ($ESTADO/registro.log), una línea por decisión de firma. Sin secretos.
+registrar() { printf '%s %s\n' "$(ahora)" "$1" >> "$ESTADO/registro.log" 2>/dev/null || true; }
+
+# fallar <etapa>: nada se levantó todavía; avisa por el buzón y sale 1 (lo que corría sigue corriendo).
+fallar() {
+  avisar ISLA_DESPLIEGUE_FALLIDO "$1"
+  echo "DESPLIEGUE_FALLIDO etiqueta=$etiqueta etapa=$1"
+  exit 1
+}
+
 # secretos_faltan: imprime «consumidor/archivo» de cada archivo de `secrets:` del compose (docker compose config) que
 # no existe o está vacío. La isla no puede leerlos (0400 de otro uid) pero sí verlos: -s solo usa stat. Nunca lee ni
 # imprime su contenido; la salida de config (que trae el entorno interpolado) no sale de esta función.
+# Con la firma exigida, del mismo `config` (una sola llamada) imprime además «@imagen <servicio>» por cada servicio que
+# se sondea o corre el smoke y cuya imagen NO es exactamente <slug>-app:<etiqueta>: la etiqueta local que se acaba de
+# verificar tiene que ser la que el compose levanta, no otra con el mismo nombre de repo.
 secretos_faltan() {
   local cfg archivos f
+  local -a vigilados=("${SERVICIOS[@]}")
   cfg=$(compose "$etiqueta" config --format json 2>/dev/null) || return 1
   archivos=$(jq -r '(.secrets // {}) | to_entries[] | .value.file // empty' <<<"$cfg" 2>/dev/null) || return 1
+  if [[ $FIRMA_SALTAR == false ]]; then
+    [[ -z $SMOKE_CMD ]] || vigilados+=("$SMOKE_SERVICIO")
+    jq -r --arg img "$SLUG-app:$etiqueta" '. as $c | $ARGS.positional | unique[]
+      | select(($c.services[.].image // "") != $img) | "@imagen \(.)"' --args "${vigilados[@]}" <<<"$cfg" 2>/dev/null ||
+      return 1
+  fi
   cfg=""
   while IFS= read -r f; do
     [[ -z $f || -s $f ]] || printf '%s\n' "${f#"${f%/*/*}/"}"
   done <<<"$archivos"
 }
 
+# conf_confiable: desplegar.json es un archivo regular (no un enlace), de root, sin escritura de grupo ni de otros, en
+# una carpeta de root. Si algo no calza, no se usa: lo pudo escribir la isla.
+conf_confiable() {
+  local modo
+  [[ -f $CONF && ! -L $CONF ]] || return 1
+  [[ $(stat -c %u -- "$CONF" 2>/dev/null) == "$CONF_DUENO" ]] || return 1
+  modo=$(stat -c %a -- "$CONF" 2>/dev/null) || return 1
+  [[ $modo =~ ^[0-7]{3,4}$ ]] && (((8#$modo & 8#022) == 0)) || return 1
+  [[ $(stat -c %u -- "$(dirname -- "$CONF")" 2>/dev/null) == "$CONF_DUENO" ]]
+}
+
+# conf_mal <motivo>: desplegar.json no es de fiar o no tiene la forma: falla cerrado, sin bajar ni levantar nada.
+conf_mal() {
+  printf 'error: %s: %s\n' "$CONF" "$1" >&2
+  fallar configuracion
+}
+
+# desplegar.json: {"version":1,"slug","repo","canal","firma_saltar": false | {"hasta":"AAAA-MM-DD","motivo"},
+# "smoke": null | {"cmd","servicio","compose":[…]}}. firma_saltar es una excepción de transición con vencimiento: nunca
+# un «true» sin fecha. Separador «|» (ningún campo válido lo trae): con tabulador, read juntaría los campos vacíos.
+conf_confiable || conf_mal "tiene que ser un archivo regular de root, sin escritura de grupo ni de otros (rol islas)"
+conf=$(head -c 4096 -- "$CONF" 2>/dev/null) || conf=""
+campos=$(jq -r 'select(.version == 1) | [.slug, .repo, .canal,
+  (.firma_saltar | if . == false then "no"
+    elif type == "object" and (.hasta | type) == "string" and (.motivo | type) == "string" then .hasta
+    else "mal" end),
+  (.smoke.cmd // ""), (.smoke.servicio // "app"), ((.smoke.compose // []) | join(" "))] | join("|")' \
+  <<<"$conf" 2>/dev/null) || campos=""
+IFS='|' read -r SLUG REPO CANAL FIRMA_HASTA SMOKE_CMD SMOKE_SERVICIO SMOKE_COMPOSE resto <<<"$campos"
+[[ -n $campos && -z ${resto:-} ]] || conf_mal "no se entiende"
+[[ $SLUG =~ ^[a-z][a-z0-9]{2,19}$ && $REPO =~ ^[A-Za-z0-9-]{1,39}/[A-Za-z0-9_.-]{1,100}$ ]] ||
+  conf_mal "slug o repo fuera de forma"
+[[ $CANAL == estable || $CANAL == adelantado ]] || conf_mal "canal tiene que ser estable o adelantado"
+FIRMA_SALTAR=true
+if [[ $FIRMA_HASTA == no ]]; then
+  FIRMA_SALTAR=false
+elif [[ ! $FIRMA_HASTA =~ ^20[0-9]{2}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$ ]]; then
+  conf_mal "firma_saltar tiene que ser false o {hasta: AAAA-MM-DD, motivo}"
+fi
+re_smoke='^[A-Za-z0-9][A-Za-z0-9 _:./=-]{0,199}$'
+[[ -z $SMOKE_CMD || $SMOKE_CMD =~ $re_smoke ]] || conf_mal "smoke.cmd inválido"
+[[ $SMOKE_SERVICIO =~ ^[a-z0-9][a-z0-9_-]{0,62}$ ]] || conf_mal "smoke.servicio inválido"
+read -r -a smoke_archivos <<<"$SMOKE_COMPOSE"
+for a in "${smoke_archivos[@]}"; do
+  [[ $a =~ ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$ ]] || conf_mal "smoke.compose inválido (solo nombres de archivo)"
+done
+
+# La excepción de firma vence: pasada su fecha la isla ya no despliega sin firma (falla cerrado, antes de tocar docker).
+if [[ $FIRMA_SALTAR == true && $HOY > $FIRMA_HASTA ]]; then
+  registrar "EXCEPCION_VENCIDA etiqueta=$etiqueta isla=$SLUG hasta=$FIRMA_HASTA"
+  avisar ISLA_DESPLIEGUE_FALLIDO firma
+  echo "DESPLIEGUE_FALLIDO etiqueta=$etiqueta etapa=firma motivo=excepcion_vencida"
+  exit 1
+fi
+
 if ! faltan=$(secretos_faltan); then
   avisar ISLA_DESPLIEGUE_FALLIDO config
   echo "DESPLIEGUE_FALLIDO etiqueta=$etiqueta etapa=config"
   exit 1
 fi
+imagenes=$(grep '^@imagen ' <<<"$faltan" | cut -d' ' -f2 | paste -sd, -) || imagenes=""
+faltan=$(grep -v '^@imagen ' <<<"$faltan") || faltan=""
+if [[ -n $imagenes ]]; then
+  printf 'error: el compose no usa %s en: %s\n' "$SLUG-app:$etiqueta" "$imagenes" >&2
+  fallar configuracion
+fi
 if [[ -n $faltan ]]; then
   avisar ISLA_DESPLIEGUE_FALLIDO secretos
   echo "DESPLIEGUE_FALLIDO etiqueta=$etiqueta etapa=secretos faltan=$(sort -u <<<"$faltan" | paste -sd, -)"
   exit 1
 fi
 
+# 0b. Firma y atestación de la imagen de la app, por digest, antes de levantar nada.
+digest="-" firma=saltada
+if [[ $FIRMA_SALTAR == true ]]; then
+  # El salto nunca pasa en silencio: bitácora de la isla y alerta por el buzón (islas-vigia la pasa al log de alertas).
+  registrar "FIRMA_SALTADA etiqueta=$etiqueta isla=$SLUG hasta=$FIRMA_HASTA"
+  avisar ISLA_FIRMA_SALTADA firma
+else
+  rama=main
+  [[ $CANAL == adelantado ]] && rama=develop
+  identidad="^https://github\\.com/${REPO//./\\.}/\\.github/workflows/imagen\\.yml@refs/heads/${rama}\$"
+  imagen="ghcr.io/${REPO,,}"
+  "$DOCKER" pull --quiet "$imagen:$etiqueta" > /dev/null 2>&1 || fallar pull
+  ref=""
+  while IFS= read -r linea; do
+    if [[ $linea == "$imagen@"* && ${linea#*@} =~ ^sha256:[0-9a-f]{64}$ ]]; then
+      ref=$linea
+      break
+    fi
+  done < <("$DOCKER" image inspect --format '{{range .RepoDigests}}{{println .}}{{end}}' "$imagen:$etiqueta" 2>/dev/null)
+  [[ -n $ref ]] || fallar pull
+  cosign_args=(--certificate-identity-regexp "$identidad" --certificate-oidc-issuer "$EMISOR")
+  if ! "$COSIGN" verify "${cosign_args[@]}" "$ref" > /dev/null 2>&1; then
+    registrar "FIRMA_INVALIDA etiqueta=$etiqueta digest=${ref#*@}"
+    fallar firma
+  fi
+  if ! "$COSIGN" verify-attestation --type cyclonedx "${cosign_args[@]}" "$ref" > /dev/null 2>&1; then
+    registrar "ATESTACION_INVALIDA etiqueta=$etiqueta digest=${ref#*@}"
+    fallar atestacion
+  fi
+  "$DOCKER" tag "$ref" "$SLUG-app:$etiqueta" > /dev/null 2>&1 || fallar pull
+  digest=${ref#*@} firma=verificada
+  registrar "FIRMA_VERIFICADA etiqueta=$etiqueta digest=$digest canal=$CANAL"
+fi
+
 if ! compose "$etiqueta" pull --ignore-buildable --quiet; then
   avisar ISLA_DESPLIEGUE_FALLIDO pull
   echo "DESPLIEGUE_FALLIDO etiqueta=$etiqueta etapa=pull"
@@ -137,6 +287,9 @@
     [[ -z $anterior ]] || guardar anterior "$anterior"
     guardar actual "$etiqueta"
   fi
+  # Lo que quedó corriendo: lo lee isla-canal para comparar con el canal (digest «-» = firma saltada).
+  guardar despliegue.json "$(jq -cn --arg e "$etiqueta" --arg d "$digest" --arg f "$firma" --arg t "$(ahora)" \
+    '{etiqueta: $e, digest: $d, firma: $f, desplegado_el: $t}')"
   echo "DESPLIEGUE_OK etiqueta=$etiqueta anterior=${anterior:--}"
   exit 0
 fi
```

**Verificación**

1. Con los tests y stubs escritos y `isla-desplegar` sin tocar:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 1 --rojo 'bats tests/isla-desplegar-firma.bats'`
   → falla (17 de 19 en rojo; ya pasan «con la firma verificada no hay alerta de salto» y «vuelta atrás tras una firma buena»).
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 1 'PATH=/usr/bin:$PATH bats tests/isla-desplegar.bats tests/isla-desplegar-firma.bats tests/isla-calify.bats tests/islas-ghcr-runbook.bats'`
   → salida 0; `isla-desplegar.bats` 18 ok y `isla-desplegar-firma.bats` 19 ok.
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 1 'shellcheck roles/islas/files/isla-desplegar roles/islas/files/islas-vigia tests/stubs/isla-desplegar-docker tests/stubs/isla-desplegar-cosign'`
   → salida 0, sin salida.

**Criterios de aceptación:** los tres en verde; el diff de `tests/isla-desplegar.bats` es solo el de `setup()` y
`buzon()`; el script no imprime nada nuevo por stdout ni stderr en un despliegue bueno; una conf que no es de root o
con modo 0666 no despliega aunque traiga una excepción vigente; una excepción vencida o mal formada no despliega;
un compose que no usa `<slug>-app:<etiqueta>` no despliega; en el script no queda ninguna lectura de
`ISLA_DESPLEGAR_CONF` y `docker compose config` se llama una sola vez.

## Tarea 2: paso 3b, smoke posdespliegue y `smoke.json`

**Archivos:** crear `tests/isla-desplegar-smoke.bats`; modificar `roles/islas/files/isla-desplegar`. (El stub de docker
ya distingue la sonda del smoke desde la tarea 1.)

**Contrato**

- Solo si `desplegar.json` trae `smoke`: después de que la ventana de `/readyz` pasa completa, **una** vez,
  `APP_REVISION=<etiqueta> timeout $ISLA_SMOKE_ESPERA docker compose --project-directory … --env-file … -f <archivos> exec -T <servicio> <palabras de cmd>`.
  Sin shell: `cmd` ya validado, partido por espacios. `<archivos>` = `smoke.compose` o, si viene vacío, los del
  despliegue.
- Salida distinta de 0 (o `timeout`) → `etapa=smoke` y la misma rama de vuelta atrás que `up` y `readyz`
  (`DESPLIEGUE_REVERTIDO` / `DESPLIEGUE_FALLIDO … (sin etiqueta anterior…)` / `DESPLIEGUE_REVERSION_FALLIDA`). La
  vuelta atrás no corre el smoke de la anterior: basta su `/readyz`, como hoy.
- `smoke.json` se escribe siempre que el smoke corrió, en el sitio (sin archivo temporal: la carpeta es de root). Si
  es un enlace o no se puede escribir: `aviso: no se pudo escribir <ruta>` por stderr y el despliegue sigue.
- La salida del smoke no se imprime ni se guarda. De sus líneas JSON `{"chequeo","ok","ms"}` solo se toma el nombre
  de los chequeos con `ok == false` que cumplan `^[a-z0-9_.-]{1,40}$`, como mucho 10.
- `detalle` nunca pasa de **200 caracteres**, prefijo incluido (tope del tablero): cada nombre se añade solo si cabe
  entero (`largo actual + separador + nombre <= 200`); el primero que no cabe corta la lista. Peor caso probado:
  etiqueta de 128 caracteres y diez nombres de 40 → entra uno (192 caracteres).
- `ISLA_SMOKE_ESPERA` fuera de `^[1-9][0-9]{0,3}$` → sale 2.

**Test (rojo primero).** `tests/isla-desplegar-smoke.bats`, completo:

```bash
#!/usr/bin/env bats
# isla-desplegar, paso 3b (plan desplegar-firma-canales, tarea 2; spec desplegar §4.3.2): tras la ventana de /readyz corre
# el smoke del proyecto (`docker compose exec -T <servicio> <cmd>`, de desplegar.json) y, si sale distinto de 0, vuelve a
# la etiqueta anterior igual que el paso 4. Deja el resultado en <estado común>/<slug>/smoke.json para el tablero.
# docker simulado (tests/stubs/isla-desplegar-docker). Mismo patrón que tests/isla-desplegar.bats.
bats_require_minimum_version 1.5.0
load ayudante

D="$RAIZ/roles/islas/files/isla-desplegar"
S="$RAIZ/tests/stubs"

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log" STUB_DIR="$BATS_TEST_TMPDIR/stub"
  export DOCKER_BIN="$S/isla-desplegar-docker" COSIGN_BIN="$S/isla-desplegar-cosign" SLEEP_BIN=true
  export ISLA_ENV_FILE="$BATS_TEST_TMPDIR/app.env" ISLA_PROYECTO_DIR="$BATS_TEST_TMPDIR/repo"
  export ISLA_ESTADO_DIR="$BATS_TEST_TMPDIR/estado" ISLA_BUZON="$BATS_TEST_TMPDIR/buzon/calify"
  export ISLA_COMPOSE_ARCHIVOS="docker-compose.endurecido.yml" ISLA_READYZ_SERVICIOS="api" ISLA_VENTANA=10 ISLA_INTERVALO=10
  export ISLA_DESPLEGAR_MODO_TEST=1 ISLA_DESPLEGAR_CONF_TEST="$BATS_TEST_TMPDIR/conf/desplegar.json"
  export ISLA_DESPLEGAR_DUENO_TEST="$(id -u)" ISLA_ESTADO_COMUN="$BATS_TEST_TMPDIR/hefesto-estado"
  SMOKE="$ISLA_ESTADO_COMUN/calify/smoke.json"
  mkdir -p "$STUB_DIR" "$ISLA_PROYECTO_DIR" "$ISLA_BUZON" "$ISLA_ESTADO_COMUN/calify" "$BATS_TEST_TMPDIR/conf"
  : > "$STUB_LOG"
  : > "$ISLA_ENV_FILE"
  conf '.'
}

# conf <filtro jq>: desplegar.json con smoke (firma saltada: la firma se prueba en isla-desplegar-firma.bats).
conf() {
  jq -c "$1" <<<'{"version":1,"slug":"calify","repo":"buguenocesar92/calify-fit-api","canal":"estable","firma_saltar":{"hasta":"2099-12-31","motivo":"aun construye su imagen en la isla"},"smoke":{"cmd":"php artisan smoke","servicio":"app","compose":[]}}' \
    > "$ISLA_DESPLEGAR_CONF_TEST"
  chmod 0644 "$ISLA_DESPLEGAR_CONF_TEST"
}
# El aviso del salto de firma (ISLA_FIRMA_SALTADA) se prueba en isla-desplegar-firma.bats: aquí buzon solo muestra las
# alertas del despliegue.
buzon() { cat "$ISLA_BUZON"/*.alerta 2>/dev/null | grep -v '^ISLA_FIRMA_SALTADA ' || true; }
estado_previo() { mkdir -p "$ISLA_ESTADO_DIR"; printf '%s\n' "$1" > "$ISLA_ESTADO_DIR/actual"; }
BASE_COMPOSE() { printf 'docker compose --project-directory %s --env-file %s' "$ISLA_PROYECTO_DIR" "$ISLA_ENV_FILE"; }

@test "smoke en verde: corre una vez, después de la ventana de /readyz, y deja smoke.json con ok=true" {
  run "$D" v1
  [ "$status" -eq 0 ] || { echo "$output"; cat "$STUB_LOG"; false; }
  [ "$output" = "DESPLIEGUE_OK etiqueta=v1 anterior=-" ]
  grep -qxF "APP_REVISION=v1 $(BASE_COMPOSE) -f docker-compose.endurecido.yml exec -T app php artisan smoke" "$STUB_LOG"
  [ "$(grep -c ' exec -T app php artisan smoke$' "$STUB_LOG")" -eq 1 ]
  # Después de la última sonda de /readyz (ventana 10 s cada 10 s: 2 sondas).
  [ "$(grep -n ' curl -fsS ' "$STUB_LOG" | tail -n 1 | cut -d: -f1)" -lt "$(grep -n ' php artisan smoke$' "$STUB_LOG" | cut -d: -f1)" ]
  [ "$(jq -c '[.fuente, .slug, .ok, .detalle]' "$SMOKE")" = '["smoke","calify",true,"etiqueta=v1 rc=0"]' ]
  [ "$(jq -r 'keys | join(",")' "$SMOKE")" = "detalle,fuente,medido_el,ok,slug" ]
  # La forma que valida el tablero (plan desplegar-tablero-costo): ISO con zona y detalle sin caracteres raros.
  jq -e '(.medido_el | test("^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$"))
    and (.detalle | test("^[\\p{L}\\p{N} _.,:;=/()+%-]{0,200}$"))' "$SMOKE"
  [ "$(cat "$ISLA_ESTADO_DIR/actual")" = v1 ]
  [ -z "$(buzon)" ]
}

@test "smoke en rojo: revierte a la anterior (etapa smoke) y smoke.json nombra los chequeos fallidos, sin su salida" {
  estado_previo v1
  printf '%s\n' '{"chequeo":"rutas","ok":true,"ms":12}' '{"chequeo":"cola","ok":false,"ms":3000}' \
    'Aviso: SECRETO-EN-LA-SALIDA' '{"chequeo":"base; rm -rf /","ok":false,"ms":1}' '{"chequeo":"login_panel","ok":false,"ms":9}' \
    > "$BATS_TEST_TMPDIR/salida-smoke"
  STUB_SMOKE_RC=1 STUB_SMOKE_SALIDA="$BATS_TEST_TMPDIR/salida-smoke" run "$D" v2
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_REVERTIDO etiqueta=v2 anterior=v1 etapa=smoke" ]
  [ "$(buzon)" = "ISLA_DESPLIEGUE_REVERTIDO etiqueta=v2 anterior=v1 etapa=smoke" ]
  [ "$(cat "$STUB_DIR/corriendo")" = v1 ]
  [ "$(cat "$ISLA_ESTADO_DIR/actual")" = v1 ]
  [ "$(jq -c '[.ok, .detalle]' "$SMOKE")" = '[false,"etiqueta=v2 rc=1 fallidos=cola,login_panel"]' ]
  # Ni la salida del smoke ni un nombre de chequeo fuera de forma llegan al archivo, al buzón o a la terminal.
  [[ "$output" != *SECRETO* ]]
  run grep -rl 'SECRETO-EN-LA-SALIDA\|rm -rf' "$ISLA_ESTADO_COMUN" "$ISLA_BUZON" "$ISLA_ESTADO_DIR"
  [ "$status" -eq 1 ]
  # La vuelta atrás no corre el smoke de nuevo: basta /readyz de la anterior (igual que el paso 4).
  [ "$(grep -c ' php artisan smoke$' "$STUB_LOG")" -eq 1 ]
}

@test "smoke.json: detalle nunca pasa de 200 caracteres (tope del tablero), con los nombres que quepan enteros" {
  # Peor caso: etiqueta de 128 caracteres y diez chequeos fallidos de 40 caracteres cada uno.
  local etiqueta nombre i
  etiqueta="v$(printf 'e%.0s' {1..127})"
  [ "${#etiqueta}" -eq 128 ]
  for i in 0 1 2 3 4 5 6 7 8 9; do
    nombre="chequeo_${i}_$(printf 'x%.0s' {1..30})"
    [ "${#nombre}" -eq 40 ]
    printf '{"chequeo":"%s","ok":false,"ms":1}\n' "$nombre"
  done > "$BATS_TEST_TMPDIR/salida-smoke"
  STUB_SMOKE_RC=1 STUB_SMOKE_SALIDA="$BATS_TEST_TMPDIR/salida-smoke" run "$D" "$etiqueta"
  [ "$status" -eq 1 ]
  local detalle
  detalle=$(jq -r .detalle "$SMOKE")
  [ "${#detalle}" -le 200 ] || { echo "largo: ${#detalle}"; false; }
  # 142 de prefijo + « fallidos=» + un nombre entero = 192; el segundo ya no cabe y no se corta por la mitad.
  [ "$detalle" = "etiqueta=$etiqueta rc=1 fallidos=chequeo_0_$(printf 'x%.0s' {1..30})" ]
  jq -e '.detalle | test("^[\\p{L}\\p{N} _.,:;=/()+%-]{0,200}$")' "$SMOKE"
  # Caso corto: caben todos y no se pierde ninguno.
  rm -f "$ISLA_BUZON"/*.alerta
  STUB_SMOKE_RC=1 STUB_SMOKE_SALIDA="$BATS_TEST_TMPDIR/salida-smoke" run "$D" v9
  [ "$(jq -r '.detalle | length' "$SMOKE")" -le 200 ]
  [ "$(jq -r '.detalle | split("fallidos=")[1] | split(",") | length' "$SMOKE")" -eq 4 ]
}

@test "smoke en rojo sin etiqueta anterior: FALLIDO etapa=smoke y no queda como desplegada" {
  STUB_SMOKE_RC=3 run "$D" v1
  [ "$status" -eq 1 ]
  [[ "$output" == "DESPLIEGUE_FALLIDO etiqueta=v1 etapa=smoke"* ]]
  [ "$(buzon)" = "ISLA_DESPLIEGUE_FALLIDO etiqueta=v1 anterior=- etapa=smoke" ]
  [ ! -e "$ISLA_ESTADO_DIR/actual" ]
  [ "$(jq -c '[.ok, .detalle]' "$SMOKE")" = '[false,"etiqueta=v1 rc=3"]' ]
}

@test "sin smoke en desplegar.json el paso se salta: ni exec extra ni smoke.json" {
  conf '.smoke = null'
  run "$D" v1
  [ "$status" -eq 0 ]
  [ "$(grep -c ' exec ' "$STUB_LOG")" -eq 2 ]
  [ "$(grep -c 'artisan' "$STUB_LOG")" -eq 0 ]
  [ ! -e "$SMOKE" ]
}

@test "servicio por omisión app; servicio y compose propios del smoke se respetan" {
  conf '.smoke = {"cmd": "php artisan smoke"}'
  run "$D" v1
  [ "$status" -eq 0 ]
  grep -qF ' -f docker-compose.endurecido.yml exec -T app php artisan smoke' "$STUB_LOG"
  : > "$STUB_LOG"
  conf '.smoke = {"cmd": "bin/smoke --rapido", "servicio": "backoffice", "compose": ["docker-compose.endurecido.yml", "extra.yml"]}'
  run "$D" v2
  [ "$status" -eq 0 ]
  grep -qxF "APP_REVISION=v2 $(BASE_COMPOSE) -f docker-compose.endurecido.yml -f extra.yml exec -T backoffice bin/smoke --rapido" \
    "$STUB_LOG"
  # El despliegue (up y sondas) sigue con los archivos de ISLA_COMPOSE_ARCHIVOS.
  grep -qxF "APP_REVISION=v2 $(BASE_COMPOSE) -f docker-compose.endurecido.yml up -d --wait --wait-timeout 300 --no-build" \
    "$STUB_LOG"
}

@test "el smoke no corre si /readyz ya falló" {
  estado_previo v1
  STUB_READYZ_FALLA=v2 run "$D" v2
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_REVERTIDO etiqueta=v2 anterior=v1 etapa=readyz" ]
  [ "$(grep -c 'artisan' "$STUB_LOG")" -eq 0 ]
  [ ! -e "$SMOKE" ]
}

@test "smoke.json no se puede escribir (o es un enlace): avisa por stderr y el despliegue no falla por eso" {
  rmdir "$ISLA_ESTADO_COMUN/calify"
  run --separate-stderr "$D" v1
  [ "$status" -eq 0 ]
  [ "$output" = "DESPLIEGUE_OK etiqueta=v1 anterior=-" ]
  [[ "$stderr" == *"aviso: no se pudo escribir $SMOKE"* ]]
  mkdir -p "$ISLA_ESTADO_COMUN/calify"
  : > "$BATS_TEST_TMPDIR/ajeno"
  ln -s "$BATS_TEST_TMPDIR/ajeno" "$SMOKE"
  run --separate-stderr "$D" v2
  [ "$status" -eq 0 ]
  [[ "$stderr" == *"aviso: no se pudo escribir"* ]]
  [ ! -s "$BATS_TEST_TMPDIR/ajeno" ]
}

@test "ISLA_SMOKE_ESPERA fuera de forma: sale 2 sin llamar a docker" {
  ISLA_SMOKE_ESPERA=2m run "$D" v1
  [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
}
```

**Implementación de referencia** (diff contra el resultado de la tarea 1):

```diff
--- a/roles/islas/files/isla-desplegar
+++ b/roles/islas/files/isla-desplegar
@@ -16,7 +16,9 @@
 #   1. pull de las imágenes de esa etiqueta inmutable (las que se construyen en la isla se saltan: --ignore-buildable)
 #   2. up -d --wait --no-build con APP_REVISION=<etiqueta> (el compose de la app etiqueta sus imágenes con ella)
 #   3. /readyz de cada servicio de ISLA_READYZ_SERVICIOS durante ISLA_VENTANA segundos, cada ISLA_INTERVALO
-#   4. si 2 o 3 fallan: vuelve a la etiqueta anterior (la última que pasó la ventana) y avisa por el buzón de alertas
+#   3b. smoke (spec §4.3.2): si desplegar.json trae smoke, `docker compose exec -T <servicio> <cmd>` tras la ventana;
+#      deja /var/lib/hefesto-estado/<slug>/smoke.json ({"fuente","slug","ok","detalle","medido_el"}). Sin smoke: se salta.
+#   4. si 2, 3 o 3b fallan: vuelve a la etiqueta anterior (la última que pasó la ventana) y avisa por el buzón de alertas
 #      de la isla (islas-vigia lo pasa al log de alertas). NO revierte migraciones de base de datos: un esquema ya
 #      migrado queda migrado; por eso las migraciones se escriben compatibles con la versión anterior.
 # Salida: 0 DESPLIEGUE_OK · 1 DESPLIEGUE_FALLIDO o DESPLIEGUE_REVERTIDO · 2 uso o configuración · 3 otro despliegue en
@@ -55,6 +57,8 @@
   [[ $HOY =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}$ ]] || error "ISLA_DESPLEGAR_HOY_TEST tiene que ser AAAA-MM-DD"
 fi
 COSIGN="${COSIGN_BIN:-/usr/local/bin/cosign}"
+ESTADO_COMUN="${ISLA_ESTADO_COMUN:-/var/lib/hefesto-estado}"
+SMOKE_ESPERA="${ISLA_SMOKE_ESPERA:-120}"
 EMISOR=https://token.actions.githubusercontent.com
 read -r -a ARCHIVOS <<<"${ISLA_COMPOSE_ARCHIVOS:-docker-compose.endurecido.yml}"
 read -r -a SERVICIOS <<<"${ISLA_READYZ_SERVICIOS:-api}"
@@ -66,6 +70,7 @@
 ((EUID != 0)) || error "isla-desplegar no corre como root: correrlo como el usuario de la isla"
 [[ $VENTANA =~ ^[0-9]{1,4}$ && $INTERVALO =~ ^[1-9][0-9]{0,3}$ && $ESPERA =~ ^[1-9][0-9]{0,4}$ ]] ||
   error "ISLA_VENTANA, ISLA_INTERVALO o ISLA_ESPERA_UP no son números"
+[[ $SMOKE_ESPERA =~ ^[1-9][0-9]{0,3}$ ]] || error "ISLA_SMOKE_ESPERA no es un número"
 [[ $URL =~ ^http://(localhost|127\.0\.0\.1):[0-9]{2,5}/[A-Za-z0-9/_.-]{0,100}$ ]] ||
   error "ISLA_READYZ_URL tiene que ser http://localhost:<puerto>/<ruta> (dentro del contenedor)"
 ((${#ARCHIVOS[@]} > 0 && ${#SERVICIOS[@]} > 0)) || error "faltan ISLA_COMPOSE_ARCHIVOS o ISLA_READYZ_SERVICIOS"
@@ -140,6 +145,32 @@
   exit 1
 }
 
+# smoke <revisión>: paso 3b. Corre el smoke del proyecto dentro del contenedor (sin shell: palabras ya validadas) y deja
+# el resultado para el tablero. La salida del smoke no se imprime ni se guarda: solo el nombre de los chequeos fallidos
+# (una línea JSON {"chequeo","ok","ms"} por chequeo), filtrado por forma.
+smoke() {
+  local rev=$1 salida rc fallidos detalle sep f ok=true archivo="$ESTADO_COMUN/$SLUG/smoke.json"
+  salida=$(APP_REVISION="$rev" timeout "$SMOKE_ESPERA" "$DOCKER" compose "${smoke_args[@]}" exec -T "$SMOKE_SERVICIO" \
+    "${smoke_cmd[@]}" 2>/dev/null)
+  rc=$?
+  fallidos=$(jq -Rr 'fromjson? | select(type == "object" and .ok == false) | .chequeo
+    | select(type == "string" and test("^[a-z0-9_.-]{1,40}$"))' <<<"$salida" 2>/dev/null | head -n 10 | paste -sd, -)
+  # El tablero no admite más de 200 caracteres en detalle: los nombres entran enteros mientras quepan.
+  detalle="etiqueta=$rev rc=$rc" sep=" fallidos="
+  for f in ${fallidos//,/ }; do
+    ((${#detalle} + ${#sep} + ${#f} <= 200)) || break
+    detalle+="$sep$f" sep=","
+  done
+  ((rc == 0)) || ok=false
+  # En el servidor el archivo ya existe (lo crea el rol, de la isla, en una carpeta de root): se escribe en el sitio.
+  if [[ -L $archivo ]] || ! { jq -cn --arg slug "$SLUG" --argjson ok "$ok" --arg detalle "$detalle" \
+    --arg medido "$(ahora)" '{fuente: "smoke", slug: $slug, ok: $ok, detalle: $detalle, medido_el: $medido}' \
+    > "$archivo"; } 2>/dev/null; then
+    printf 'aviso: no se pudo escribir %s\n' "$archivo" >&2
+  fi
+  ((rc == 0))
+}
+
 # secretos_faltan: imprime «consumidor/archivo» de cada archivo de `secrets:` del compose (docker compose config) que
 # no existe o está vacío. La isla no puede leerlos (0400 de otro uid) pero sí verlos: -s solo usa stat. Nunca lee ni
 # imprime su contenido; la salida de config (que trae el entorno interpolado) no sale de esta función.
@@ -205,9 +236,13 @@
 re_smoke='^[A-Za-z0-9][A-Za-z0-9 _:./=-]{0,199}$'
 [[ -z $SMOKE_CMD || $SMOKE_CMD =~ $re_smoke ]] || conf_mal "smoke.cmd inválido"
 [[ $SMOKE_SERVICIO =~ ^[a-z0-9][a-z0-9_-]{0,62}$ ]] || conf_mal "smoke.servicio inválido"
+read -r -a smoke_cmd <<<"$SMOKE_CMD"
 read -r -a smoke_archivos <<<"$SMOKE_COMPOSE"
+((${#smoke_archivos[@]} > 0)) || smoke_archivos=("${ARCHIVOS[@]}")
+smoke_args=(--project-directory "$PROYECTO" --env-file "$ENV_FILE")
 for a in "${smoke_archivos[@]}"; do
   [[ $a =~ ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$ ]] || conf_mal "smoke.compose inválido (solo nombres de archivo)"
+  smoke_args+=(-f "$a")
 done
 
 # La excepción de firma vence: pasada su fecha la isla ya no despliega sin firma (falla cerrado, antes de tocar docker).
@@ -280,6 +315,8 @@
   etapa=up
 elif ! ventana "$etiqueta"; then
   etapa=readyz
+elif [[ -n $SMOKE_CMD ]] && ! smoke "$etiqueta"; then
+  etapa=smoke
 fi
 
 if [[ -z $etapa ]]; then
```

**Verificación**

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 2 --rojo 'bats tests/isla-desplegar-smoke.bats'`
   → falla (7 de 9 en rojo; ya pasan «sin smoke… se salta» y «el smoke no corre si /readyz ya falló»).
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 2 'PATH=/usr/bin:$PATH bats tests/isla-desplegar.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats tests/isla-calify.bats'`
   → salida 0 (18 + 19 + 9 ok, más `isla-calify.bats`).
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 2 'shellcheck roles/islas/files/isla-desplegar'`
   → salida 0.

**Criterios de aceptación:** los tres en verde; el test de `tests/isla-desplegar.bats` que cuenta `artisan|migrate`
en el log (`:111`) sigue en 0 (sin `smoke`, nada corre dentro de la app).

## Tarea 3: el rol escribe `desplegar.json`, instala cosign y prepara el estado común

**Archivos**

- Crear `roles/islas/templates/desplegar.json.j2` y `tests/islas-desplegar-rol.bats`.
- Modificar `roles/islas/defaults/main.yml`, `roles/islas/vars/main.yml`, `roles/islas/tasks/validar.yml`,
  `roles/islas/tasks/isla.yml` y `roles/islas/tasks/main.yml`.

**Contrato**

- `validar.yml` gana dos tareas, antes de «Validar el runner de cada isla (opcional)»: «Validar las islas que saltan
  la verificación de firma» (mensaje con `ISLAS_FIRMA`: mapa `{slug: {hasta, motivo}}` con exactamente esas claves,
  slug existente, `hasta` cadena `^20[0-9]{2}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$`, `motivo` de 5 a 120
  caracteres sin metacaracteres; la lista de slugs o un `true` se rechazan) y «Validar canal y smoke de cada isla
  (opcionales)» (mensaje
  con `ISLAS_SMOKE`). Una isla sin `canal` ni `smoke` sigue pasando sin cambios.
- `desplegar.json` sale de `desplegar.json.j2` a `{{ islas_preparado }}/desplegar.json`, root:isla 0640. **No** se
  copia al home ni se añade al bucle «Copiar la configuración a su home» (hay tests que leen ese bucle:
  `tests/islas.bats:85`, `:1062`; `tests/islas-runner-opcional.bats:84`). El nombre de las tareas nuevas no empieza
  por «Copiar la configuración a su home».
- cosign: `get_url` a `/usr/local/bin/cosign` 0755 con `checksum: sha256:…` de `islas_cosign_sha256[islas_cosign_arch]`.
  No cambies la versión ni los sha256: son los publicados para `v3.1.6`.
- Estado común: `/var/lib/hefesto-estado` y `/var/lib/hefesto-estado/<slug>` root:root 0755; `smoke.json` solo si la
  isla declara `smoke`, del usuario de la isla, 0644, `force: false`.
- La tarea «Instalar islas-caddy, islas-vigia, isla-limpieza e isla-desplegar» no cambia de nombre
  (`tests/isla-desplegar.bats:266`).

**Test (rojo primero).** `tests/islas-desplegar-rol.bats`, completo:

```bash
#!/usr/bin/env bats
# Rol islas: lo que isla-desplegar necesita para la firma y el smoke (plan desplegar-firma-canales, tarea 3; spec
# desplegar §4.5 y §4.3.2). Valida canal, smoke e islas_firma_saltar, escribe desplegar.json (root:isla, sin secretos),
# instala cosign fijado por sha256 y prepara el estado común. Mismo patrón que tests/islas-ghcr-validar.bats: ansible en
# local (tests/render), nunca contra el servidor.
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/islas"
RELLENO=$(printf 'x%.0s' {1..48})
ISLA='{"slug":"calify","entrada":"borde","uid":2110,"puerto":18010,"subred":"10.210.10.0/24","dominio":"api.calify.test","repo":"buguenocesar92/calify-fit-api","recursos":{"cpus":2,"memoria":"3G","pids":2048}}'
# Una excepción de firma bien formada: fecha de vencimiento (entre comillas) y motivo.
EXC='{"hasta":"2026-12-29","motivo":"construye su imagen en la isla"}'
SECRETOS="{\"calify\":{\"DB_PASSWORD\":\"db$RELLENO\",\"DB_ROOT_PASSWORD\":\"root$RELLENO\",\"REDIS_PASSWORD\":\"redis$RELLENO\",\"APP_KEY\":\"app$RELLENO\"}}"

validar() {
  local lista=$1
  shift
  ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" \
    -e "tareas=$R/tasks/validar.yml" \
    -e "@$R/defaults/main.yml" \
    -e islas_activo=true \
    -e "{\"islas_lista\":$lista}" \
    -e "{\"islas_secretos\":$SECRETOS}" "$@" </dev/null 2>&1
}

# conf <isla json> [argumentos extra]: desplegar.json renderizado para esa isla.
conf() {
  local isla=$1
  shift
  mkdir -p "$BATS_TEST_TMPDIR/conf"
  renderizar roles/islas/templates/desplegar.json.j2 "$BATS_TEST_TMPDIR/conf/desplegar.json" \
    -e "@$R/defaults/main.yml" -e "{\"isla\":$isla}" -i localhost, "$@"
}

@test "validar: sin canal ni smoke sigue pasando; canal y smoke bien formados pasan" {
  local isla
  run validar "[$ISLA]"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  isla=$(jq -c '. + {canal: "adelantado", smoke: {cmd: "php artisan smoke", servicio: "app", compose: ["docker-compose.endurecido.yml"]}}' <<<"$ISLA")
  run validar "[$isla]"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  isla=$(jq -c '. + {smoke: {cmd: "php artisan smoke"}}' <<<"$ISLA")
  run validar "[$isla]" -e "{\"islas_firma_saltar\":{\"calify\":$EXC}}"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "validar: rechaza canal, smoke o islas_firma_saltar fuera de forma" {
  local mod isla
  for mod in \
    '.canal = "beta"' \
    '.smoke = "php artisan smoke"' \
    '.smoke = {servicio: "app"}' \
    '.smoke = {cmd: "php artisan smoke; id"}' \
    '.smoke = {cmd: "$(id)"}' \
    '.smoke = {cmd: "php artisan smoke", servicio: "App x"}' \
    '.smoke = {cmd: "php artisan smoke", compose: ["../x.yml"]}' \
    '.smoke = {cmd: "php artisan smoke", compose: []}' \
    '.smoke = {cmd: "php artisan smoke", compose: "a.yml"}' \
    '.smoke = {cmd: "php artisan smoke", extra: 1}'; do
    isla=$(jq -c "$mod" <<<"$ISLA")
    run validar "[$isla]"
    [ "$status" -ne 0 ] || { echo "pasó: $mod"; false; }
    [[ "$output" == *ISLAS_SMOKE* ]] || { echo "sin ISLAS_SMOKE: $mod"; echo "$output"; false; }
  done
  # La excepción es un mapa por isla con vencimiento: ni la lista de antes, ni un «true», ni una fecha suelta.
  for mod in "{\"otra\":$EXC}" '["calify"]' '"calify"' '{"calify":true}' '{"calify":{"hasta":"2026-12-29"}}' \
    '{"calify":{"motivo":"sin fecha de vencimiento"}}' '{"calify":{"hasta":"29-12-2026","motivo":"fecha al reves"}}' \
    '{"calify":{"hasta":"2026-13-01","motivo":"mes imposible"}}' '{"calify":{"hasta":20261229,"motivo":"fecha sin comillas"}}' \
    '{"calify":{"hasta":"2026-12-29","motivo":"x"}}' '{"calify":{"hasta":"2026-12-29","motivo":"con; punto y coma $(id)"}}' \
    '{"calify":{"hasta":"2026-12-29","motivo":"motivo valido","extra":1}}'; do
    run validar "[$ISLA]" -e "{\"islas_firma_saltar\":$mod}"
    [ "$status" -ne 0 ] || { echo "pasó: $mod"; false; }
    [[ "$output" == *ISLAS_FIRMA* ]] || { echo "sin ISLAS_FIRMA: $mod"; echo "$output"; false; }
  done
}

@test "desplegar.json: isla sin campos nuevos exige firma, canal estable y sin smoke" {
  conf "$ISLA"
  [ "$(jq -c . "$BATS_TEST_TMPDIR/conf/desplegar.json")" = \
    '{"version":1,"slug":"calify","repo":"buguenocesar92/calify-fit-api","canal":"estable","firma_saltar":false,"smoke":null}' ]
}

@test "desplegar.json: canal, smoke con sus valores por omisión y la excepción de firma solo si el slug está en el mapa" {
  local isla
  isla=$(jq -c '. + {canal: "adelantado", smoke: {cmd: "php artisan smoke"}}' <<<"$ISLA")
  conf "$isla" -e "{\"islas_firma_saltar\":{\"calify\":$EXC,\"portal\":$EXC}}"
  [ "$(jq -c . "$BATS_TEST_TMPDIR/conf/desplegar.json")" = \
    '{"version":1,"slug":"calify","repo":"buguenocesar92/calify-fit-api","canal":"adelantado","firma_saltar":{"hasta":"2026-12-29","motivo":"construye su imagen en la isla"},"smoke":{"cmd":"php artisan smoke","servicio":"app","compose":[]}}' ]
  isla=$(jq -c '. + {smoke: {cmd: "bin/smoke", servicio: "backoffice", compose: ["a.yml", "b.yml"]}}' <<<"$ISLA")
  conf "$isla" -e "{\"islas_firma_saltar\":{\"portal\":$EXC}}"
  [ "$(jq -c '[.firma_saltar, .smoke]' "$BATS_TEST_TMPDIR/conf/desplegar.json")" = \
    '[false,{"cmd":"bin/smoke","servicio":"backoffice","compose":["a.yml","b.yml"]}]' ]
}

@test "desplegar.json renderizado lo acepta isla-desplegar tal cual (contrato rol ↔ script)" {
  local isla
  isla=$(jq -c '. + {smoke: {cmd: "php artisan smoke"}}' <<<"$ISLA")
  conf "$isla" -e "{\"islas_firma_saltar\":{\"calify\":$EXC}}"
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log" STUB_DIR="$BATS_TEST_TMPDIR/stub"
  export DOCKER_BIN="$RAIZ/tests/stubs/isla-desplegar-docker" SLEEP_BIN=true ISLA_VENTANA=0
  export ISLA_DESPLEGAR_HOY_TEST=2026-11-29
  export ISLA_ENV_FILE="$BATS_TEST_TMPDIR/app.env" ISLA_PROYECTO_DIR="$BATS_TEST_TMPDIR/repo"
  export ISLA_ESTADO_DIR="$BATS_TEST_TMPDIR/estado" ISLA_BUZON="$BATS_TEST_TMPDIR/buzon"
  export ISLA_DESPLEGAR_MODO_TEST=1 ISLA_DESPLEGAR_CONF_TEST="$BATS_TEST_TMPDIR/conf/desplegar.json"
  export ISLA_DESPLEGAR_DUENO_TEST="$(id -u)" ISLA_ESTADO_COMUN="$BATS_TEST_TMPDIR/hefesto-estado"
  mkdir -p "$STUB_DIR" "$ISLA_PROYECTO_DIR" "$ISLA_BUZON" "$ISLA_ESTADO_COMUN/calify"
  : > "$STUB_LOG"
  : > "$ISLA_ENV_FILE"
  run "$R/files/isla-desplegar" v1
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qF ' exec -T app php artisan smoke' "$STUB_LOG"
  [ "$(jq -r .ok "$ISLA_ESTADO_COMUN/calify/smoke.json")" = true ]
  # La misma conf, el día después de su vencimiento, ya no despliega.
  ISLA_DESPLEGAR_HOY_TEST=2026-12-30 run "$R/files/isla-desplegar" v2
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=v2 etapa=firma motivo=excepcion_vencida" ]
}

@test "rol: desplegar.json va a islas_preparado root:isla 0640 y el estado común no deja a la isla plantar enlaces" {
  run tarea roles/islas/tasks/isla.yml "Configuración de isla-desplegar (firma, canal y smoke) — isla {{ isla.slug }}"
  [[ "$output" == *'"src": "desplegar.json.j2"'* ]]
  [[ "$output" == *'"dest": "{{ islas_preparado }}/desplegar.json"'* ]]
  [[ "$output" == *'"owner": "root"'* && "$output" == *'"group": "{{ islas_usuario }}"'* && "$output" == *'"mode": "0640"'* ]]
  run tarea roles/islas/tasks/main.yml "Directorio de estado común (lo lee el tablero)"
  [[ "$output" == *'"path": "/var/lib/hefesto-estado"'* && "$output" == *'"mode": "0755"'* ]]
  run tarea roles/islas/tasks/isla.yml "Carpeta de estado común de la isla {{ isla.slug }}"
  [[ "$output" == *'"path": "/var/lib/hefesto-estado/{{ isla.slug }}"'* ]]
  [[ "$output" == *'"owner": "root"'* && "$output" == *'"group": "root"'* && "$output" == *'"mode": "0755"'* ]]
  run tarea roles/islas/tasks/isla.yml "Archivo del smoke posdespliegue de la isla {{ isla.slug }}"
  [[ "$output" == *'"dest": "/var/lib/hefesto-estado/{{ isla.slug }}/smoke.json"'* ]]
  [[ "$output" == *'"owner": "{{ islas_usuario }}"'* && "$output" == *'"force": false'* ]]
  [[ "$output" == *'"when": "isla.smoke is defined"'* ]]
}

@test "rol: cosign se instala fijado por versión y sha256 (nunca latest ni sin verificar)" {
  run tarea roles/islas/tasks/main.yml "Instalar cosign (binario oficial verificado por sha256)"
  [[ "$output" == *'"dest": "/usr/local/bin/cosign"'* ]]
  [[ "$output" == *'"checksum": "sha256:{{ islas_cosign_sha256[islas_cosign_arch] }}"'* ]]
  [[ "$output" == *'"mode": "0755"'* ]]
  grep -qx 'islas_cosign_version: "3.1.6"' "$R/defaults/main.yml"
  grep -qx '  amd64: 318a99ade4156a0c4113aa983b46c0a0830fa7896a096c63121ee47b610a94c6' "$R/defaults/main.yml"
  grep -qx '  arm64: bbb2ebc765f483cf9fac42da8763dddc2b55b350ee12ea0c44a520a6d6d52334' "$R/defaults/main.yml"
  grep -q 'sigstore/cosign/releases/download/v{{ islas_cosign_version }}/cosign-linux-{{ islas_cosign_arch }}' "$R/vars/main.yml"
  grep -qx 'islas_firma_saltar: {}' "$R/defaults/main.yml"
}
```

**Implementación de referencia.** `roles/islas/templates/desplegar.json.j2`:

```jinja
{{ {
  'version': 1,
  'slug': isla.slug,
  'repo': isla.repo,
  'canal': isla.canal | default('estable'),
  'firma_saltar': ({
    'hasta': islas_firma_saltar[isla.slug].hasta,
    'motivo': islas_firma_saltar[isla.slug].motivo,
  } if isla.slug in islas_firma_saltar else false),
  'smoke': ({
    'cmd': isla.smoke.cmd,
    'servicio': isla.smoke.servicio | default('app'),
    'compose': isla.smoke.compose | default([]),
  } if isla.smoke is defined else none),
} | to_json }}
```

`roles/islas/defaults/main.yml` (al final del archivo):

```diff
--- a/roles/islas/defaults/main.yml
+++ b/roles/islas/defaults/main.yml
@@ -215,3 +215,20 @@
   cloudflare/cloudflared:2025.11.1@sha256:89ee50efb1e9cb2ae30281a8a404fed95eb8f02f0a972617526f8c5b417acae2
 # Uid del contenedor cloudflared (usuario nonroot de la imagen): dueño en el host del archivo del token.
 islas_cloudflared_uid: 65532
+
+# --- Firma de la imagen, smoke y canales (spec desplegar §4.5 y §4.3.2) -----------------------------------------
+# isla-desplegar verifica con cosign (keyless) la firma y la atestación CycloneDX de ghcr.io/<repo de la isla> antes de
+# levantar. Las islas que todavía construyen su imagen en la isla (sin imagen firmada) se nombran AQUÍ, una por una,
+# como excepción de TRANSICIÓN con vencimiento: {<slug>: {hasta: "AAAA-MM-DD", motivo: <por qué>}} (la fecha entre
+# comillas). Es el único modo de saltar la verificación; cada salto alerta (ISLA_FIRMA_SALTADA) y, pasado `hasta`,
+# isla-desplegar falla cerrado: DESPLIEGUE_FALLIDO etapa=firma motivo=excepcion_vencida.
+islas_firma_saltar: {}
+# cosign: binario oficial fijado por versión y sha256 (cosign_checksums.txt de la release, leído el 2026-11-29). Subir
+# de versión = cambiar los tres valores juntos.
+islas_cosign_version: "3.1.6"
+islas_cosign_sha256:
+  amd64: 318a99ade4156a0c4113aa983b46c0a0830fa7896a096c63121ee47b610a94c6
+  arm64: bbb2ebc765f483cf9fac42da8763dddc2b55b350ee12ea0c44a520a6d6d52334
+# Campos opcionales por isla: canal: estable | adelantado (estable por omisión) y
+# smoke: {cmd: <comando sin shell>, servicio: <servicio del compose, app por omisión>, compose: [<archivo>, …]}.
+# smoke NO va en env (las claves ISLA_* las pone el rol): llega a isla-desplegar por desplegar.json.
```

`roles/islas/vars/main.yml` (al final):

```diff
--- a/roles/islas/vars/main.yml
+++ b/roles/islas/vars/main.yml
@@ -3,3 +3,6 @@
 islas_runner_url: >-
   https://github.com/actions/runner/releases/download/v{{ islas_runner_version }}/actions-runner-linux-{{
   islas_runner_arch }}-{{ islas_runner_version }}.tar.gz
+islas_cosign_arch: "{{ {'x86_64': 'amd64', 'aarch64': 'arm64'}[ansible_facts.architecture | default('x86_64')] }}"
+islas_cosign_url: >-
+  https://github.com/sigstore/cosign/releases/download/v{{ islas_cosign_version }}/cosign-linux-{{ islas_cosign_arch }}
```

`roles/islas/tasks/validar.yml`:

```diff
--- a/roles/islas/tasks/validar.yml
+++ b/roles/islas/tasks/validar.yml
@@ -57,6 +57,65 @@
     loop_var: isla
     label: "{{ isla.slug }}"
 
+# Firma, canal y smoke (spec desplegar §4.5 y §4.3.2). canal elige la identidad que cosign exige (main o develop);
+# smoke.cmd se ejecuta sin shell dentro del contenedor (palabras separadas por espacios, sin comillas ni
+# metacaracteres);
+# islas_firma_saltar nombra, una por una, las islas sin imagen firmada, cada una con su fecha de vencimiento y su
+# motivo: una excepción sin fecha no se acepta. Todo llega a isla-desplegar por desplegar.json.
+- name: Validar las islas que saltan la verificación de firma
+  ansible.builtin.assert:
+    that:
+      - islas_firma_saltar is mapping
+      - islas_firma_saltar.keys() | difference(islas_lista | map(attribute='slug') | list) | length == 0
+      - islas_firma_saltar.values() | reject('mapping') | list | length == 0
+      - islas_firma_saltar.values() | select('mapping') | map('list') | map('sort') | unique | list
+        in [[], [['hasta', 'motivo']]]
+      - islas_firma_excepciones | map(attribute='hasta') | reject('string') | list | length == 0
+      - islas_firma_excepciones | map(attribute='hasta') | select('string') | reject('match', re_fecha) | list
+        | length == 0
+      - islas_firma_excepciones | map(attribute='motivo') | reject('string') | list | length == 0
+      - islas_firma_excepciones | map(attribute='motivo') | select('string') | reject('match', re_motivo) | list
+        | length == 0
+    fail_msg: >-
+      ISLAS_FIRMA: islas_firma_saltar es un mapa {<slug de islas_lista>: {hasta: "AAAA-MM-DD", motivo: <texto de 5 a
+      120 caracteres>}} con exactamente esas dos claves y la fecha entre comillas. Es una excepción de transición: sin
+      fecha de vencimiento no se acepta, y un slug que no existe tampoco.
+    quiet: true
+  vars:
+    islas_firma_excepciones: >-
+      {{ islas_firma_saltar.values() | select('mapping') | selectattr('hasta', 'defined')
+         | selectattr('motivo', 'defined') | list if islas_firma_saltar is mapping else [] }}
+    re_fecha: '^20[0-9]{2}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$'
+    re_motivo: '^[A-Za-z0-9áéíóúñÁÉÍÓÚÑ ,.:;()_/-]{5,120}$'
+
+- name: Validar canal y smoke de cada isla (opcionales)
+  ansible.builtin.assert:
+    that:
+      - isla.canal | default('estable') in ['estable', 'adelantado']
+      - islas_smoke is mapping
+      - isla.smoke is not defined or (islas_smoke.keys() | difference(['cmd', 'servicio', 'compose']) | length == 0)
+      - isla.smoke is not defined or (islas_smoke.cmd | default('')) is string
+      - isla.smoke is not defined or (islas_smoke.cmd | default('')) is match('^[A-Za-z0-9][A-Za-z0-9 _:./=-]{0,199}$')
+      - (islas_smoke.servicio | default('app')) is string
+      - (islas_smoke.servicio | default('app')) is match('^[a-z0-9][a-z0-9_-]{0,62}$')
+      - islas_smoke_compose is sequence and islas_smoke_compose is not string
+      - islas_smoke.compose is not defined or (islas_smoke_compose | length > 0 and islas_smoke_compose | length <= 5)
+      - islas_smoke_compose | reject('string') | list | length == 0
+      - islas_smoke_compose | select('string') | reject('match', re_archivo) | list | length == 0
+    fail_msg: >-
+      ISLAS_SMOKE: isla {{ isla.slug }}: canal es estable o adelantado; smoke es un mapa {cmd, servicio, compose}
+      con cmd ^[A-Za-z0-9][A-Za-z0-9 _:./=-]{0,199}$ (se ejecuta sin shell), servicio ^[a-z0-9][a-z0-9_-]{0,62}$
+      (app por omisión) y compose una lista de 1 a 5 nombres de archivo (sin rutas).
+    quiet: true
+  vars:
+    islas_smoke: "{{ isla.smoke | default({}) }}"
+    islas_smoke_compose: "{{ (isla.smoke | default({})).compose | default([]) }}"
+    re_archivo: '^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$'
+  loop: "{{ islas_lista }}"
+  loop_control:
+    loop_var: isla
+    label: "{{ isla.slug }}"
+
 # El runner de GitHub es OPCIONAL por isla (auditoría A-2): un runner permanente (Restart=always) controla el dockerd
 # rootless de la isla y, con los archivos del uid del contenedor, puede leer sus secretos. runner es booleano (true
 # por omisión) y, si es false, la isla no puede declarar runner_labels: no hay runner que las use.
```

`roles/islas/tasks/isla.yml`:

```diff
--- a/roles/islas/tasks/isla.yml
+++ b/roles/islas/tasks/isla.yml
@@ -225,6 +225,37 @@
   no_log: true
   diff: false
 
+# desplegar.json: lo que isla-desplegar necesita saber de la isla y no puede ir en su .env (validar.yml prohíbe ISLA_*
+# en env): repo y canal (identidad de la firma), si salta la verificación (islas_firma_saltar) y el smoke del paso 3b.
+# Se queda en islas_preparado (root:isla 0640): la isla lo lee y no lo puede cambiar. Sin secretos.
+- name: Configuración de isla-desplegar (firma, canal y smoke) — isla {{ isla.slug }}
+  ansible.builtin.template:
+    src: desplegar.json.j2
+    dest: "{{ islas_preparado }}/desplegar.json"
+    owner: root
+    group: "{{ islas_usuario }}"
+    mode: "0640"
+
+# Estado que lee el tablero: la carpeta es de root (la isla no puede plantar enlaces en ella) y smoke.json es de la
+# isla, que lo reescribe en el sitio desde isla-desplegar. force: false: nunca se pisa lo que ya midió.
+- name: Carpeta de estado común de la isla {{ isla.slug }}
+  ansible.builtin.file:
+    path: "/var/lib/hefesto-estado/{{ isla.slug }}"
+    state: directory
+    owner: root
+    group: root
+    mode: "0755"
+
+- name: Archivo del smoke posdespliegue de la isla {{ isla.slug }}
+  ansible.builtin.copy:
+    content: ""
+    dest: "/var/lib/hefesto-estado/{{ isla.slug }}/smoke.json"
+    owner: "{{ islas_usuario }}"
+    group: "{{ islas_usuario }}"
+    mode: "0644"
+    force: false
+  when: isla.smoke is defined
+
 # isla-desplegar (lo corre la isla) deja aquí sus alertas y islas-vigia (root) las pasa al log: la isla puede crear
 # archivos (wx) pero no listar ni leer los que ya están; root nunca sigue un enlace de aquí (islas-vigia).
 - name: Buzón de alertas de la isla {{ isla.slug }}
```

`roles/islas/tasks/main.yml`:

```diff
--- a/roles/islas/tasks/main.yml
+++ b/roles/islas/tasks/main.yml
@@ -103,6 +103,25 @@
         group: root
         mode: "0755"
 
+    # cosign (firma keyless y atestación del SBOM antes de desplegar): binario oficial verificado por sha256.
+    - name: Instalar cosign (binario oficial verificado por sha256)
+      ansible.builtin.get_url:
+        url: "{{ islas_cosign_url }}"
+        dest: /usr/local/bin/cosign
+        checksum: "sha256:{{ islas_cosign_sha256[islas_cosign_arch] }}"
+        owner: root
+        group: root
+        mode: "0755"
+
+    # Lo leen el tablero y los timers de los otros carriles: una subcarpeta por isla (isla.yml).
+    - name: Directorio de estado común (lo lee el tablero)
+      ansible.builtin.file:
+        path: /var/lib/hefesto-estado
+        state: directory
+        owner: root
+        group: root
+        mode: "0755"
+
     - name: Descargar el runner de GitHub (binario oficial verificado por sha256)
       ansible.builtin.get_url:
         url: "{{ islas_runner_url }}"
```

**Verificación**

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 3 --rojo 'PATH=/usr/bin:$PATH bats tests/islas-desplegar-rol.bats'`
   → falla (no existen la plantilla ni las tareas).
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 3 'PATH=/usr/bin:$PATH bats tests/islas-desplegar-rol.bats tests/islas-ghcr-validar.bats tests/isla-desplegar.bats'`
   → salida 0 (`islas-desplegar-rol.bats` 7 ok).
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 3 'uvx --from yamllint yamllint -s roles/islas'`
   → salida 0 (líneas de 120 como máximo, `.yamllint`).
4. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 3 'uvx --from ansible-lint ansible-lint roles/islas'`
   → «Passed: 0 failure(s), 0 warning(s)», salida 0.

**Criterios de aceptación:** los cuatro en verde; el `desplegar.json` renderizado lo acepta `isla-desplegar` sin
adaptación (test «contrato rol ↔ script»); ningún valor de `islas_secretos` aparece en `desplegar.json`.

## Tarea 4: `isla-canal` e `islas-canales` (timer de canales, sin el rol)

**Archivos:** crear `roles/islas/files/isla-canal` (0755), `roles/islas/files/islas-canales` (0755),
`tests/stubs/islas-canales-runuser` (0755), `tests/stubs/islas-canales-gh` (0755) y `tests/islas-canales.bats`.
Reutiliza los stubs `isla-desplegar-docker` e `isla-desplegar-cosign` de la tarea 1.

**Contrato**

- `isla-canal`: ver «Contratos». Lee el mismo `desplegar.json`, con la misma regla de ruta fija (las variables
  `ISLA_DESPLEGAR_*_TEST` solo en modo de test y nunca bajo `/usr/local`); con una excepción de firma (`firma_saltar` distinto de `false`) sale 2. No repite
  la comprobación de dueño y modo: lo que mide lo vuelve a validar root contra `canales.conf`. Nunca llama a
  `docker compose`, `docker tag` ni levanta nada.
- `islas-canales`: lee `/etc/islas/canales.conf` (`slug uid canal repo`, una isla por línea; `#` comenta) y el token
  de `/etc/islas/canales/gh-token`. Variables: `ISLAS_CANALES_CONF`, `ISLAS_CANALES_TOKEN`, `ISLAS_CANALES_ESTADO`
  (`/var/lib/islas-canales`), `ISLAS_CANALES_REPO` (obligatoria, `dueño/nombre`), `ISLAS_CANALES_BASE` (`main`),
  `ISLAS_CANALES_ESPERA` (`900` s), `ISLAS_RAIZ` (`/srv/islas`), `GH_BIN`, `RUNUSER_BIN`, `ISLA_CANAL_BIN`.
- Mide con
  `runuser -u isla-<slug> -- /usr/bin/env -i HOME=<raíz>/<slug> PATH=… XDG_RUNTIME_DIR=/run/user/<uid> DOCKER_HOST=unix:///run/user/<uid>/docker.sock <isla-canal>`:
  entorno limpio, sin el token.
- Lo que devuelve la isla es dato: `slug`, `canal` y `repo` tienen que ser los de `canales.conf`; `digest`
  `^sha256:[0-9a-f]{64}$`; `revision` vacía o 40 hex; `desplegado` un digest o `-`. Si no: `etapa=medir`.
- Solo llama a GitHub cuando `digest != desplegado` y ese digest no está ya en `<estado>/<slug>.propuesto`. Seis
  llamadas a `gh api` como mucho. **Rama nueva:** ¿existe la rama?, sha de la base, crear la rama, sha del archivo en
  la rama, `PUT` del archivo, `POST` del PR. **Rama que ya existe** (una pasada anterior se cortó, o el PR ya está):
  ¿existe la rama?, `GET repos/<r>/pulls?head=<dueño>:<rama>&state=open`; si devuelve un PR abierto →
  `CANAL_PR_EXISTE`; si no, **reanuda** sin recrear la rama: sha del archivo en la rama, `PUT`, `POST`. El sha del
  archivo se pide siempre con `?ref=<rama>` (no la base): así el reintento actualiza el archivo que dejó el intento
  anterior. El token va **solo** en el entorno de esas llamadas (`GH_TOKEN`).
- Un fallo en una isla no corta las demás. `.propuesto` se escribe **solo** con un PR abierto confirmado (la URL que
  devuelve el `POST`, o el PR abierto encontrado); nunca porque la rama exista. Un PR cerrado sin fusionar no se
  reabre: su digest ya quedó en `.propuesto`.
- El script no contiene ninguna llamada que despliegue, fusione o toque docker.

**Test (rojo primero).** Stubs nuevos. `tests/stubs/islas-canales-runuser`:

```bash
#!/usr/bin/env bash
# Stub de runuser para tests/islas-canales.bats. Registra "runuser <args>" en STUB_LOG y, en vez de cambiar de usuario,
# imprime lo que habría medido isla-canal para esa isla: el archivo $STUB_DIR/medida-<slug> (nada si no está) y sale con
# el contenido de $STUB_DIR/medida-rc-<slug> (0 por omisión). Uso real: runuser -u isla-<slug> -- <comando…>.
echo "runuser $*" >> "${STUB_LOG:?}"
[[ ${1:-} == -u && ${2:-} == isla-* && ${3:-} == -- ]] || exit 64
slug=${2#isla-}
[[ ! -f ${STUB_DIR:?}/medida-$slug ]] || cat -- "$STUB_DIR/medida-$slug"
exit "$(cat "$STUB_DIR/medida-rc-$slug" 2>/dev/null || echo 0)"
```

`tests/stubs/islas-canales-gh`:

```bash
#!/usr/bin/env bash
# Stub de gh para tests/islas-canales.bats. Registra "gh <args>" en STUB_LOG (con «token=si|no» según GH_TOKEN, nunca su
# valor) y simula la API de GitHub de infra-contabo sin red:
#   api repos/<r>/git/ref/heads/canales/…   ¿existe la rama del PR? sale 0 si STUB_GH_RAMA_RC=0 o si una llamada
#                                           anterior la creó ($STUB_DIR/rama-creada); si no, 1 (no existe)
#   api repos/<r>/pulls?head=…&state=open   imprime STUB_GH_PR_ABIERTO (la URL del PR abierto; nada si no hay)
#   api repos/<r>/git/ref/heads/<base>      imprime STUB_GH_BASE_SHA (40 «c» por omisión)
#   api -X POST repos/<r>/git/refs          sale con STUB_GH_REFS_RC (0) y, si es 0, deja $STUB_DIR/rama-creada
#   api repos/<r>/contents/…?ref=…          imprime STUB_GH_PREVIO y sale 0 si está; si no, sale 1 (404)
#   api -X PUT repos/<r>/contents/…         sale con STUB_GH_PUT_RC (0)
#   api -X POST repos/<r>/pulls             imprime STUB_GH_PR_URL y sale con STUB_GH_PR_RC (0)
tiene=no
[[ -n ${GH_TOKEN:-} ]] && tiene=si
echo "gh token=$tiene $*" >> "${STUB_LOG:?}"
[[ ${1:-} == api ]] || exit 64
todo=" $* "
case $todo in
  *" -X POST "*"/git/refs "*)
    [[ ${STUB_GH_REFS_RC:-0} != 0 ]] || : > "${STUB_DIR:?}/rama-creada"
    exit "${STUB_GH_REFS_RC:-0}"
    ;;
  *" -X PUT "*"/contents/"*) exit "${STUB_GH_PUT_RC:-0}" ;;
  *" -X POST "*"/pulls "*)
    echo "${STUB_GH_PR_URL-https://github.com/buguenocesar92/infra-contabo/pull/99}"
    exit "${STUB_GH_PR_RC:-0}"
    ;;
  *"/pulls?head="*)
    [[ -z ${STUB_GH_PR_ABIERTO:-} ]] || echo "$STUB_GH_PR_ABIERTO"
    exit 0
    ;;
  *"/git/ref/heads/canales/"*)
    [[ -e ${STUB_DIR:?}/rama-creada ]] && exit 0
    exit "${STUB_GH_RAMA_RC:-1}"
    ;;
  *"/git/ref/heads/"*)
    echo "${STUB_GH_BASE_SHA-$(printf 'c%.0s' {1..40})}"
    exit 0
    ;;
  *"/contents/"*)
    [[ -n ${STUB_GH_PREVIO:-} ]] || exit 1
    echo "$STUB_GH_PREVIO"
    exit 0
    ;;
esac
exit 64
```

`tests/islas-canales.bats`, completo:

```bash
#!/usr/bin/env bats
# Timer de canales (plan desplegar-firma-canales, tarea 4; spec desplegar §4.5): isla-canal mide, como la isla, el último
# digest firmado de su canal; islas-canales (root) lo compara con el desplegado y, si difieren, abre un PR en
# infra-contabo. Nunca despliega. docker, cosign, runuser y gh simulados (tests/stubs): nada toca GHCR, sigstore ni
# GitHub. Mismo patrón que tests/isla-desplegar.bats.
bats_require_minimum_version 1.5.0
load ayudante

M="$RAIZ/roles/islas/files/isla-canal"
C="$RAIZ/roles/islas/files/islas-canales"
S="$RAIZ/tests/stubs"
DIGEST="sha256:$(printf 'a%.0s' {1..64})"
VIEJO="sha256:$(printf 'b%.0s' {1..64})"
REV=$(printf 'd%.0s' {1..40})
IMAGEN="ghcr.io/buguenocesar92/calify-fit-api"
INFRA="buguenocesar92/infra-contabo"
FALSO="ghp_$(printf 'F%.0s' {1..36})"

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log" STUB_DIR="$BATS_TEST_TMPDIR/stub"
  mkdir -p "$STUB_DIR"
  : > "$STUB_LOG"
  # --- isla-canal (como la isla)
  export DOCKER_BIN="$S/isla-desplegar-docker" COSIGN_BIN="$S/isla-desplegar-cosign"
  export ISLA_ESTADO_DIR="$BATS_TEST_TMPDIR/estado" ISLA_DESPLEGAR_MODO_TEST=1
  export ISLA_DESPLEGAR_CONF_TEST="$BATS_TEST_TMPDIR/desplegar.json"
  export STUB_REPODIGESTS="$IMAGEN@$DIGEST" STUB_REVISION="$REV"
  mkdir -p "$ISLA_ESTADO_DIR"
  conf '.'
  # --- islas-canales (root)
  export ISLAS_CANALES_CONF="$BATS_TEST_TMPDIR/canales.conf" ISLAS_CANALES_TOKEN="$BATS_TEST_TMPDIR/gh-token"
  export ISLAS_CANALES_ESTADO="$BATS_TEST_TMPDIR/islas-canales" ISLAS_CANALES_REPO="$INFRA"
  export GH_BIN="$S/islas-canales-gh" RUNUSER_BIN="$S/islas-canales-runuser" ISLA_CANAL_BIN="$M"
  printf '# slug uid canal repo\ncalify 2110 estable buguenocesar92/calify-fit-api\n' > "$ISLAS_CANALES_CONF"
  printf '%s\n' "$FALSO" > "$ISLAS_CANALES_TOKEN"
  unset GH_TOKEN
}

conf() {
  jq -c "$1" <<<'{"version":1,"slug":"calify","repo":"buguenocesar92/calify-fit-api","canal":"estable","firma_saltar":false,"smoke":null}' \
    > "$ISLA_DESPLEGAR_CONF_TEST"
}
desplegado() { printf '{"etiqueta":"v1","digest":"%s","firma":"verificada","desplegado_el":"2026-11-28T00:00:00Z"}\n' "$1" > "$ISLA_ESTADO_DIR/despliegue.json"; }
# medida <slug> <filtro jq>: lo que el stub de runuser devuelve como salida de isla-canal para esa isla.
medida() {
  jq -c "$2" <<<"{\"slug\":\"calify\",\"canal\":\"estable\",\"repo\":\"buguenocesar92/calify-fit-api\",\"digest\":\"$DIGEST\",\"revision\":\"$REV\",\"desplegado\":\"$VIEJO\"}" \
    > "$STUB_DIR/medida-$1"
}
gh_llamadas() { grep -c '^gh ' "$STUB_LOG" || true; }

# --- isla-canal ---------------------------------------------------------------------------------------------------

@test "isla-canal: baja la etiqueta del canal, verifica firma y atestación por digest e imprime una línea JSON" {
  desplegado "$VIEJO"
  run "$M"
  [ "$status" -eq 0 ] || { echo "$output"; cat "$STUB_LOG"; false; }
  [ "$output" = "{\"slug\":\"calify\",\"canal\":\"estable\",\"repo\":\"buguenocesar92/calify-fit-api\",\"digest\":\"$DIGEST\",\"revision\":\"$REV\",\"desplegado\":\"$VIEJO\"}" ]
  local id='^https://github\.com/buguenocesar92/calify-fit-api/\.github/workflows/imagen\.yml@refs/heads/main$'
  local emisor='https://token.actions.githubusercontent.com'
  grep -qxF "APP_REVISION= docker pull --quiet $IMAGEN:estable" "$STUB_LOG"
  grep -qxF "cosign verify --certificate-identity-regexp $id --certificate-oidc-issuer $emisor $IMAGEN@$DIGEST" "$STUB_LOG"
  grep -qxF "cosign verify-attestation --type cyclonedx --certificate-identity-regexp $id --certificate-oidc-issuer $emisor $IMAGEN@$DIGEST" \
    "$STUB_LOG"
  # Solo mide: ni compose, ni tag, ni up.
  [ "$(grep -c 'docker compose\|docker tag \| up ' "$STUB_LOG")" -eq 0 ]
}

@test "isla-canal: canal adelantado = etiqueta adelantado e identidad de develop; sin despliegue.json, desplegado «-»" {
  conf '.canal = "adelantado"'
  STUB_REVISION="no-es-un-sha" run "$M"
  [ "$status" -eq 0 ]
  [ "$(jq -r '[.canal, .revision, .desplegado] | join("|")' <<<"$output")" = "adelantado||-" ]
  grep -qxF "APP_REVISION= docker pull --quiet $IMAGEN:adelantado" "$STUB_LOG"
  grep -q '@refs/heads/develop\$ ' "$STUB_LOG"
  # Un despliegue con la firma saltada (digest «-») o un archivo roto también cuentan como «-».
  desplegado "-"
  run "$M"
  [ "$(jq -r .desplegado <<<"$output")" = "-" ]
  printf 'roto\n' > "$ISLA_ESTADO_DIR/despliegue.json"
  run "$M"
  [ "$status" -eq 0 ]
  [ "$(jq -r .desplegado <<<"$output")" = "-" ]
}

@test "isla-canal: sin firma o sin atestación válidas no hay digest del canal (sale 1, sin JSON en stdout)" {
  STUB_COSIGN_VERIFY_RC=1 run --separate-stderr "$M"
  [ "$status" -eq 1 ]
  [ -z "$output" ]
  [ "$stderr" = "CANAL_FALLO etapa=firma" ]
  STUB_COSIGN_ATT_RC=1 run --separate-stderr "$M"
  [ "$status" -eq 1 ]
  [ -z "$output" ]
  [ "$stderr" = "CANAL_FALLO etapa=atestacion" ]
  STUB_IMG_PULL_RC=1 run --separate-stderr "$M"
  [ "$status" -eq 1 ]
  [ "$stderr" = "CANAL_FALLO etapa=pull" ]
  STUB_REPODIGESTS="ghcr.io/otro/repo@$DIGEST" run --separate-stderr "$M"
  [ "$status" -eq 1 ]
  [ "$stderr" = "CANAL_FALLO etapa=pull" ]
}

@test "isla-canal: una isla que salta la firma, argumentos o desplegar.json roto: sale 2 sin llamar a nada" {
  conf '.firma_saltar = {"hasta": "2099-12-31", "motivo": "aun construye en la isla"}'
  run "$M"
  [ "$status" -eq 2 ]
  conf '.firma_saltar = true'
  run "$M"
  [ "$status" -eq 2 ]
  conf '.'
  run "$M" estable
  [ "$status" -eq 2 ]
  conf '.canal = "beta"'
  run "$M"
  [ "$status" -eq 2 ]
  rm -f "$ISLA_DESPLEGAR_CONF_TEST"
  run "$M"
  [ "$status" -eq 2 ]
  # La ruta tampoco se mueve aquí fuera del modo de test.
  conf '.'
  ISLA_DESPLEGAR_MODO_TEST='' run "$M"
  [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
}

# --- islas-canales ------------------------------------------------------------------------------------------------

@test "islas-canales: el canal va por delante: crea la rama, el archivo canales/<slug>.json y el PR, y no despliega" {
  medida calify '.'
  run "$C"
  [ "$status" -eq 0 ] || { echo "$output"; cat "$STUB_LOG"; false; }
  [ "${lines[0]}" = "CANAL_PR_ABIERTO slug=calify digest=$DIGEST url=https://github.com/buguenocesar92/infra-contabo/pull/99" ]
  [ "${lines[1]}" = "CANALES_OK n=1" ]
  local rama="canales/calify-aaaaaaaaaaaa" base
  base=$(printf 'c%.0s' {1..40})
  grep -qxF "gh token=si api repos/$INFRA/git/ref/heads/$rama --silent" "$STUB_LOG"
  grep -qxF "gh token=si api repos/$INFRA/git/ref/heads/main --jq .object.sha" "$STUB_LOG"
  grep -qxF "gh token=si api -X POST repos/$INFRA/git/refs -f ref=refs/heads/$rama -f sha=$base --silent" "$STUB_LOG"
  grep -qF "gh token=si api -X PUT repos/$INFRA/contents/canales/calify.json -f message=canales: calify a aaaaaaaaaaaa (estable) -f content=" "$STUB_LOG"
  grep -qF "gh token=si api -X POST repos/$INFRA/pulls -f title=canales: calify a aaaaaaaaaaaa (estable) -f head=$rama -f base=main -f body=" "$STUB_LOG"
  # El archivo propuesto: digest, revisión y canal; nada más que metadatos.
  local contenido
  contenido=$(grep -o ' -f content=[A-Za-z0-9+/=]*' "$STUB_LOG" | cut -d= -f2- | base64 -d)
  [ "$(jq -c 'del(.propuesto_el)' <<<"$contenido")" = \
    "{\"version\":1,\"slug\":\"calify\",\"canal\":\"estable\",\"repo\":\"buguenocesar92/calify-fit-api\",\"digest\":\"$DIGEST\",\"revision\":\"$REV\"}" ]
  jq -e '.propuesto_el | test("^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$")' <<<"$contenido"
  # Archivo nuevo: sin sha previo. Y recuerda lo propuesto.
  [ "$(grep -c ' -X PUT .* -f sha=' "$STUB_LOG")" -eq 0 ]
  [ "$(cat "$ISLAS_CANALES_ESTADO/calify.propuesto")" = "$DIGEST" ]
  # Nunca despliega ni toca docker: solo mide (runuser) y habla con la API de GitHub.
  [ "$(grep -c '^APP_REVISION=\|^cosign \|docker compose\|/merge' "$STUB_LOG")" -eq 0 ]
  [ "$(grep -c '^gh ' "$STUB_LOG")" -eq 6 ]
  [ "$(grep -c '^runuser ' "$STUB_LOG")" -eq 1 ]
}

@test "islas-canales: isla-canal corre como la isla, con entorno limpio y sin el token; el token nunca sale" {
  medida calify '.'
  export GH_TOKEN="otro-token-del-entorno"
  run "$C"
  [ "$status" -eq 0 ]
  grep -qxF "runuser -u isla-calify -- /usr/bin/env -i HOME=/srv/islas/calify PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin XDG_RUNTIME_DIR=/run/user/2110 DOCKER_HOST=unix:///run/user/2110/docker.sock $M" \
    "$STUB_LOG"
  [[ "$output" != *"$FALSO"* ]]
  [ "$(grep -c "$FALSO\|otro-token" "$STUB_LOG")" -eq 0 ]
  [ "$(grep -c '^gh token=no ' "$STUB_LOG")" -eq 0 ]
}

@test "islas-canales: al día (mismo digest) no llama a GitHub" {
  medida calify ".desplegado = \"$DIGEST\""
  run "$C"
  [ "$status" -eq 0 ]
  [ "${lines[0]}" = "CANAL_AL_DIA slug=calify canal=estable" ]
  [ "$(gh_llamadas)" -eq 0 ]
  [ ! -e "$ISLAS_CANALES_ESTADO/calify.propuesto" ]
}

@test "islas-canales: no repite el PR: ya propuesto (estado local) o la rama ya existe" {
  medida calify '.'
  mkdir -p "$ISLAS_CANALES_ESTADO"
  printf '%s\n' "$DIGEST" > "$ISLAS_CANALES_ESTADO/calify.propuesto"
  run "$C"
  [ "$status" -eq 0 ]
  [ "${lines[0]}" = "CANAL_YA_PROPUESTO slug=calify digest=$DIGEST" ]
  [ "$(gh_llamadas)" -eq 0 ]
  rm -f "$ISLAS_CANALES_ESTADO/calify.propuesto"
  # La rama existe Y su PR está abierto: nada más que hacer (dos llamadas: la rama y la búsqueda del PR).
  STUB_GH_RAMA_RC=0 STUB_GH_PR_ABIERTO="https://github.com/$INFRA/pull/41" run "$C"
  [ "$status" -eq 0 ]
  [ "${lines[0]}" = "CANAL_PR_EXISTE slug=calify digest=$DIGEST" ]
  [ "$(gh_llamadas)" -eq 2 ]
  grep -qxF "gh token=si api repos/$INFRA/pulls?head=buguenocesar92:canales/calify-aaaaaaaaaaaa&state=open --jq .[0].html_url // empty" \
    "$STUB_LOG"
  [ "$(cat "$ISLAS_CANALES_ESTADO/calify.propuesto")" = "$DIGEST" ]
}

@test "islas-canales: fallo a medias y reintento: la rama quedó creada sin PR; la pasada siguiente reanuda archivo y PR" {
  medida calify '.'
  # Pasada 1: crea la rama y falla al escribir el archivo. No se recuerda nada como propuesto.
  STUB_GH_PUT_RC=1 run "$C"
  [ "$status" -eq 1 ]
  [ "${lines[0]}" = "CANAL_FALLO slug=calify etapa=archivo" ]
  [ -e "$STUB_DIR/rama-creada" ]
  [ ! -e "$ISLAS_CANALES_ESTADO/calify.propuesto" ]
  # Pasada 2: la rama existe pero no hay PR abierto. NO se da por hecho: no vuelve a crear la rama, escribe el archivo
  # (con el sha que tenga en la rama) y abre el PR. Recién ahora queda como propuesto.
  : > "$STUB_LOG"
  run "$C"
  [ "$status" -eq 0 ] || { echo "$output"; cat "$STUB_LOG"; false; }
  [ "${lines[0]}" = "CANAL_PR_ABIERTO slug=calify digest=$DIGEST url=https://github.com/buguenocesar92/infra-contabo/pull/99" ]
  [ "$(grep -c ' -X POST .*/git/refs ' "$STUB_LOG")" -eq 0 ]
  [ "$(grep -c '/git/ref/heads/main ' "$STUB_LOG")" -eq 0 ]
  grep -qF "api repos/$INFRA/pulls?head=buguenocesar92:canales/calify-aaaaaaaaaaaa&state=open " "$STUB_LOG"
  grep -qxF "gh token=si api repos/$INFRA/contents/canales/calify.json?ref=canales/calify-aaaaaaaaaaaa --jq .sha" "$STUB_LOG"
  [ "$(grep -c ' -X PUT ' "$STUB_LOG")" -eq 1 ]
  [ "$(grep -c ' -X POST .*/pulls ' "$STUB_LOG")" -eq 1 ]
  [ "$(cat "$ISLAS_CANALES_ESTADO/calify.propuesto")" = "$DIGEST" ]
  # Pasada 3: ya propuesto, no llama a GitHub.
  : > "$STUB_LOG"
  run "$C"
  [ "${lines[0]}" = "CANAL_YA_PROPUESTO slug=calify digest=$DIGEST" ]
  [ "$(gh_llamadas)" -eq 0 ]
}

@test "islas-canales: el PR falla después de escribir el archivo: reintenta con el sha del archivo en la rama" {
  medida calify '.'
  STUB_GH_PR_RC=1 run "$C"
  [ "$status" -eq 1 ]
  [ "${lines[0]}" = "CANAL_FALLO slug=calify etapa=pr" ]
  [ ! -e "$ISLAS_CANALES_ESTADO/calify.propuesto" ]
  : > "$STUB_LOG"
  local previo
  previo=$(printf 'e%.0s' {1..40})
  STUB_GH_PREVIO="$previo" run "$C"
  [ "$status" -eq 0 ]
  grep -q " -X PUT .* -f branch=canales/calify-aaaaaaaaaaaa -f sha=$previo --silent$" "$STUB_LOG"
  [ "${lines[0]}" = "CANAL_PR_ABIERTO slug=calify digest=$DIGEST url=https://github.com/buguenocesar92/infra-contabo/pull/99" ]
  [ "$(cat "$ISLAS_CANALES_ESTADO/calify.propuesto")" = "$DIGEST" ]
}

@test "islas-canales: si canales/<slug>.json ya existe en la rama, lo actualiza con su sha; sin revisión va null" {
  medida calify '.revision = "" | .desplegado = "-"'
  local previo
  previo=$(printf 'e%.0s' {1..40})
  STUB_GH_PREVIO="$previo" run "$C"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qxF "gh token=si api repos/$INFRA/contents/canales/calify.json?ref=canales/calify-aaaaaaaaaaaa --jq .sha" "$STUB_LOG"
  grep -q " -X PUT .* -f branch=canales/calify-aaaaaaaaaaaa -f sha=$previo --silent$" "$STUB_LOG"
  [ "$(grep -o ' -f content=[A-Za-z0-9+/=]*' "$STUB_LOG" | cut -d= -f2- | base64 -d | jq -c .revision)" = null ]
}

@test "islas-canales: lo que mide la isla es dato: otro slug, canal o repo, o un digest fuera de forma, no abre PR" {
  local f
  for f in '.slug = "portal"' '.canal = "adelantado"' '.repo = "otro/repo"' '.digest = "sha256:corto"' \
    '.digest = "x; rm -rf /"' '.revision = "main"' '.desplegado = "v1"' '[.]' '"texto"'; do
    : > "$STUB_LOG"
    medida calify "$f"
    run "$C"
    [ "$status" -eq 1 ] || { echo "pasó: $f"; false; }
    [ "${lines[0]}" = "CANAL_FALLO slug=calify etapa=medir" ]
    [ "${lines[1]}" = "CANALES_PROBLEMAS n=1" ]
    [ "$(gh_llamadas)" -eq 0 ]
  done
  # Sin salida (isla-canal falló) o con basura: igual.
  rm -f "$STUB_DIR/medida-calify"
  echo 1 > "$STUB_DIR/medida-rc-calify"
  run "$C"
  [ "$status" -eq 1 ]
  [ "${lines[0]}" = "CANAL_FALLO slug=calify etapa=medir" ]
}

@test "islas-canales: un fallo de la API se nombra por etapa, no se recuerda como propuesto y sigue con las demás islas" {
  printf 'calify 2110 estable buguenocesar92/calify-fit-api\nportal 2101 adelantado buguenocesar92/hefesto-portal\n' \
    > "$ISLAS_CANALES_CONF"
  medida calify '.'
  # Este test recorre fallos sueltos: la rama no «queda creada» de una pasada a la siguiente.
  limpiar() { rm -f "$STUB_DIR/rama-creada"; }
  jq -c '.slug = "portal" | .canal = "adelantado" | .repo = "buguenocesar92/hefesto-portal"' "$STUB_DIR/medida-calify" \
    > "$STUB_DIR/medida-portal"
  STUB_GH_PUT_RC=1 run "$C"
  [ "$status" -eq 1 ]
  [ "${lines[0]}" = "CANAL_FALLO slug=calify etapa=archivo" ]
  [ "${lines[1]}" = "CANAL_FALLO slug=portal etapa=archivo" ]
  [ "${lines[2]}" = "CANALES_PROBLEMAS n=2" ]
  [ ! -e "$ISLAS_CANALES_ESTADO/calify.propuesto" ]
  limpiar
  STUB_GH_REFS_RC=1 run "$C"
  [ "${lines[0]}" = "CANAL_FALLO slug=calify etapa=rama" ]
  STUB_GH_BASE_SHA="no-es-sha" run "$C"
  [ "${lines[0]}" = "CANAL_FALLO slug=calify etapa=rama" ]
  STUB_GH_PR_RC=1 run "$C"
  [ "${lines[0]}" = "CANAL_FALLO slug=calify etapa=pr" ]
  limpiar
  STUB_GH_PR_URL="http://evil.example/x" run "$C"
  [ "${lines[0]}" = "CANAL_FALLO slug=calify etapa=pr" ]
  [ ! -e "$ISLAS_CANALES_ESTADO/calify.propuesto" ]
  # Sin fallos, las dos islas reciben su PR, cada una con su rama.
  limpiar
  : > "$STUB_LOG"
  run "$C"
  [ "$status" -eq 0 ]
  [ "${lines[2]}" = "CANALES_OK n=2" ]
  grep -qF ' -f head=canales/portal-aaaaaaaaaaaa -f base=main ' "$STUB_LOG"
}

@test "islas-canales: configuración inválida o sin token: sale 2 sin medir ni llamar a GitHub" {
  run "$C" algo
  [ "$status" -eq 2 ]
  ISLAS_CANALES_REPO='buguenocesar92/infra;id' run "$C"
  [ "$status" -eq 2 ]
  ISLAS_CANALES_REPO='' run "$C"
  [ "$status" -eq 2 ]
  ISLAS_CANALES_BASE='../main' run "$C"
  [ "$status" -eq 2 ]
  : > "$ISLAS_CANALES_TOKEN"
  run "$C"
  [ "$status" -eq 2 ]
  [[ "$output" == *"islas_canales_gh_token"* ]]
  printf '%s\n' "$FALSO" > "$ISLAS_CANALES_TOKEN"
  printf 'calify 2110 estable buguenocesar92/calify-fit-api extra\n' > "$ISLAS_CANALES_CONF"
  run "$C"
  [ "$status" -eq 2 ]
  printf 'Calify 2110 beta buguenocesar92/calify-fit-api\n' > "$ISLAS_CANALES_CONF"
  run "$C"
  [ "$status" -eq 2 ]
  rm -f "$ISLAS_CANALES_CONF"
  run "$C"
  [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
}

@test "islas-canales: una lista sin islas con canal termina bien sin hacer nada" {
  printf '# slug uid canal repo\n' > "$ISLAS_CANALES_CONF"
  run "$C"
  [ "$status" -eq 0 ]
  [ "$output" = "CANALES_OK n=0" ]
  [ ! -s "$STUB_LOG" ]
}
```

**Implementación de referencia.** `roles/islas/files/isla-canal`:

```bash
#!/usr/bin/env bash
# isla-canal: mide el canal de la isla (spec desplegar §4.5). Lo corre el USUARIO de la isla (nunca root), llamado por
# islas-canales con runuser: usa el login de GHCR y el dockerd rootless de la isla. NUNCA despliega ni toca el compose.
#   1. baja ghcr.io/<repo>:<canal> (etiqueta móvil estable | adelantado) y toma su digest
#   2. `cosign verify` keyless y `cosign verify-attestation --type cyclonedx` de ese digest, con la misma identidad
#      que exige isla-desplegar (imagen.yml del repo; refs/heads/main en estable, develop en adelantado)
#   3. imprime UNA línea JSON: {"slug","canal","repo","digest","revision","desplegado"}
#      digest = el último firmado del canal · revision = etiqueta org.opencontainers.image.revision de la imagen ("" si
#      no es un sha de 40 hex) · desplegado = digest de despliegue.json de isla-desplegar ("-" si no hay o se saltó)
# Salida: 0 medido · 1 CANAL_FALLO etapa=pull|firma|atestacion (stderr) · 2 uso o configuración.
set -uo pipefail
export LC_ALL=C

error() { printf 'error: %s\n' "$*" >&2; exit 2; }
fallo() { printf 'CANAL_FALLO etapa=%s\n' "$1" >&2; exit 1; }

DOCKER="${DOCKER_BIN:-docker}"
COSIGN="${COSIGN_BIN:-/usr/local/bin/cosign}"
ESTADO="${ISLA_ESTADO_DIR:-$HOME/.local/state/isla-desplegar}"
usuario=$(id -un)
# Misma regla que isla-desplegar: la ruta es fija; solo los tests la cambian, y nunca desde la copia instalada.
CONF="/var/lib/islas-preparado/${usuario#isla-}/desplegar.json"
if [[ -n ${ISLA_DESPLEGAR_CONF_TEST:-} || -n ${ISLA_DESPLEGAR_MODO_TEST:-} ]]; then
  yo=$(readlink -f -- "${BASH_SOURCE[0]}") || yo=/usr/local/desconocido
  [[ ${ISLA_DESPLEGAR_MODO_TEST:-} == 1 && $yo != /usr/local/* ]] ||
    error "ISLA_DESPLEGAR_*_TEST son solo para los tests: la copia instalada lee solo $CONF"
  CONF="${ISLA_DESPLEGAR_CONF_TEST:-$CONF}"
fi
EMISOR=https://token.actions.githubusercontent.com

(($# == 0)) || error "uso: isla-canal (sin argumentos)"
((EUID != 0)) || error "isla-canal no corre como root: lo llama islas-canales como el usuario de la isla"

conf=$(head -c 4096 -- "$CONF" 2>/dev/null) || conf=""
campos=$(jq -r 'select(.version == 1) | [.slug, .repo, .canal, (.firma_saltar == false | tostring)] | join("|")' \
  <<<"$conf" 2>/dev/null) || campos=""
IFS='|' read -r SLUG REPO CANAL FIRMA_EXIGIDA resto <<<"$campos"
[[ -n $campos && -z ${resto:-} ]] || error "falta o no se entiende $CONF (lo escribe el rol islas)"
[[ $SLUG =~ ^[a-z][a-z0-9]{2,19}$ && $REPO =~ ^[A-Za-z0-9-]{1,39}/[A-Za-z0-9_.-]{1,100}$ ]] ||
  error "desplegar.json: slug o repo fuera de forma"
[[ $CANAL == estable || $CANAL == adelantado ]] || error "desplegar.json: canal tiene que ser estable o adelantado"
[[ $FIRMA_EXIGIDA == true ]] || error "la isla $SLUG salta la firma (islas_firma_saltar): no tiene canal que medir"

rama=main
[[ $CANAL == adelantado ]] && rama=develop
identidad="^https://github\\.com/${REPO//./\\.}/\\.github/workflows/imagen\\.yml@refs/heads/${rama}\$"
imagen="ghcr.io/${REPO,,}"

"$DOCKER" pull --quiet "$imagen:$CANAL" > /dev/null 2>&1 || fallo pull
ref=""
while IFS= read -r linea; do
  if [[ $linea == "$imagen@"* && ${linea#*@} =~ ^sha256:[0-9a-f]{64}$ ]]; then
    ref=$linea
    break
  fi
done < <("$DOCKER" image inspect --format '{{range .RepoDigests}}{{println .}}{{end}}' "$imagen:$CANAL" 2>/dev/null)
[[ -n $ref ]] || fallo pull
cosign_args=(--certificate-identity-regexp "$identidad" --certificate-oidc-issuer "$EMISOR")
"$COSIGN" verify "${cosign_args[@]}" "$ref" > /dev/null 2>&1 || fallo firma
"$COSIGN" verify-attestation --type cyclonedx "${cosign_args[@]}" "$ref" > /dev/null 2>&1 || fallo atestacion

revision=$("$DOCKER" image inspect --format '{{index .Config.Labels "org.opencontainers.image.revision"}}' "$ref" \
  2>/dev/null | head -n 1) || revision=""
[[ $revision =~ ^[0-9a-f]{40}$ ]] || revision=""
desplegado=$(head -c 1024 -- "$ESTADO/despliegue.json" 2>/dev/null | jq -r '.digest // "-"' 2>/dev/null) || desplegado="-"
[[ $desplegado =~ ^sha256:[0-9a-f]{64}$ ]] || desplegado="-"

jq -cn --arg slug "$SLUG" --arg canal "$CANAL" --arg repo "$REPO" --arg digest "${ref#*@}" --arg revision "$revision" \
  --arg desplegado "$desplegado" \
  '{slug: $slug, canal: $canal, repo: $repo, digest: $digest, revision: $revision, desplegado: $desplegado}'
```

`roles/islas/files/islas-canales`:

```bash
#!/usr/bin/env bash
# islas-canales: timer de canales (spec desplegar §4.5). Lo corre root. Por cada isla de canales.conf compara el último
# digest FIRMADO de su canal (lo mide isla-canal, como la isla) con el desplegado y, si difieren, abre un PR de
# actualización en infra-contabo (canales/<slug>.json). NUNCA despliega: el PR lo revisa y lo aplica una persona.
#   canales.conf: una isla por línea, «slug uid canal repo» (lo escribe el rol; sin las islas de islas_firma_saltar)
#   token: archivo 0600 de root con un token de GitHub de SOLO contents + pull-requests de infra-contabo (sops). Va a
#   gh por el entorno (GH_TOKEN) y solo a gh: nunca en argv, en la salida ni en el entorno de isla-canal (env -i).
# Lo que mide la isla es DATO: slug, canal y repo se exigen iguales a los de canales.conf (de root) y digest y revisión
# se validan por forma. Lo peor que logra una isla es un PR con un digest suyo, que isla-desplegar vuelve a verificar.
# <estado>/<slug>.propuesto solo se escribe con un PR abierto confirmado; una pasada que se corta a medias (rama creada,
# archivo o PR fallidos) se reanuda en la siguiente.
# Salida por isla: CANAL_AL_DIA · CANAL_YA_PROPUESTO · CANAL_PR_EXISTE · CANAL_PR_ABIERTO … url=<u> ·
# CANAL_FALLO slug=<s> etapa=medir|rama|archivo|pr. Al final CANALES_OK n=<islas> (sale 0) o CANALES_PROBLEMAS n=<fallos>
# (sale 1). Sale 2 por uso o configuración.
set -uo pipefail
export LC_ALL=C
umask 077

error() { printf 'error: %s\n' "$*" >&2; exit 2; }

CONF="${ISLAS_CANALES_CONF:-/etc/islas/canales.conf}"
TOKEN="${ISLAS_CANALES_TOKEN:-/etc/islas/canales/gh-token}"
ESTADO="${ISLAS_CANALES_ESTADO:-/var/lib/islas-canales}"
INFRA="${ISLAS_CANALES_REPO:-}"
BASE="${ISLAS_CANALES_BASE:-main}"
ESPERA="${ISLAS_CANALES_ESPERA:-900}"
RAIZ_ISLAS="${ISLAS_RAIZ:-/srv/islas}"
GH="${GH_BIN:-/usr/local/bin/gh}"
RUNUSER="${RUNUSER_BIN:-/usr/sbin/runuser}"
MEDIR="${ISLA_CANAL_BIN:-/usr/local/sbin/isla-canal}"

(($# == 0)) || error "uso: islas-canales (sin argumentos)"
[[ $INFRA =~ ^[A-Za-z0-9-]{1,39}/[A-Za-z0-9_.-]{1,100}$ ]] || error "ISLAS_CANALES_REPO tiene que ser dueño/nombre"
[[ $BASE =~ ^[A-Za-z0-9][A-Za-z0-9._/-]{0,99}$ && $BASE != *..* ]] || error "ISLAS_CANALES_BASE inválida"
[[ $ESPERA =~ ^[1-9][0-9]{0,4}$ ]] || error "ISLAS_CANALES_ESPERA no es un número"
[[ $RAIZ_ISLAS =~ ^/[A-Za-z0-9/_.-]{1,100}$ ]] || error "ISLAS_RAIZ inválida"
[[ -f $CONF && ! -L $CONF ]] || error "falta $CONF (lo escribe el rol islas)"
[[ -f $TOKEN && ! -L $TOKEN && -s $TOKEN ]] || error "falta el token de GitHub en $TOKEN (sops: islas_canales_gh_token)"
token=$(head -c 400 -- "$TOKEN" | head -n 1)
[[ -n $token ]] || error "el token de GitHub está vacío"
mkdir -p -- "$ESTADO" || error "no se pudo crear $ESTADO"

# gh_api <args…>: gh api con el token solo en el entorno de ESTA llamada.
gh_api() { GH_TOKEN="$token" GH_PROMPT_DISABLED=1 "$GH" api "$@"; }

# medir <slug> <uid>: la línea JSON de isla-canal, corrido como la isla con un entorno limpio (sin el token).
medir() {
  timeout "$ESPERA" "$RUNUSER" -u "isla-$1" -- /usr/bin/env -i "HOME=$RAIZ_ISLAS/$1" \
    PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin "XDG_RUNTIME_DIR=/run/user/$2" \
    "DOCKER_HOST=unix:///run/user/$2/docker.sock" "$MEDIR" 2>/dev/null | head -c 2000
}

# abrir_pr <slug> <canal> <repo> <digest> <revision>: rama canales/<slug>-<12 hex>, canales/<slug>.json y el PR.
# Imprime la línea de resultado; devuelve 1 con CANAL_FALLO si algún paso de la API falla.
abrir_pr() {
  local slug=$1 canal=$2 repo=$3 digest=$4 revision=$5 corto rama base_sha previo contenido url cuerpo
  local -a args
  corto=${digest:7:12}
  rama="canales/$slug-$corto"
  if gh_api "repos/$INFRA/git/ref/heads/$rama" --silent > /dev/null 2>&1; then
    # La rama ya existe: o el PR está abierto, o una pasada anterior se cortó después de crearla (falló el archivo o
    # el PR). Solo un PR ABIERTO cuenta como hecho; si no lo hay, se reanuda desde el archivo.
    url=$(gh_api "repos/$INFRA/pulls?head=${INFRA%%/*}:$rama&state=open" --jq '.[0].html_url // empty' 2>/dev/null) ||
      url=""
    if [[ $url =~ ^https://github\.com/[A-Za-z0-9_./-]{1,200}$ ]]; then
      echo "CANAL_PR_EXISTE slug=$slug digest=$digest"
      return 0
    fi
  else
    base_sha=$(gh_api "repos/$INFRA/git/ref/heads/$BASE" --jq .object.sha 2>/dev/null) || base_sha=""
    if [[ ! $base_sha =~ ^[0-9a-f]{40}$ ]] || ! gh_api -X POST "repos/$INFRA/git/refs" -f "ref=refs/heads/$rama" \
      -f "sha=$base_sha" --silent > /dev/null 2>&1; then
      echo "CANAL_FALLO slug=$slug etapa=rama"
      return 1
    fi
  fi
  # El sha del archivo se pide en la RAMA del PR (recién creada desde la base, o con el archivo de un intento anterior).
  previo=$(gh_api "repos/$INFRA/contents/canales/$slug.json?ref=$rama" --jq .sha 2>/dev/null) || previo=""
  [[ $previo =~ ^[0-9a-f]{40}$ ]] || previo=""
  contenido=$(jq -n --arg slug "$slug" --arg canal "$canal" --arg repo "$repo" --arg digest "$digest" \
    --arg revision "$revision" --arg t "$(date -u +%Y-%m-%dT%H:%M:%SZ)" '{version: 1, slug: $slug, canal: $canal,
    repo: $repo, digest: $digest, revision: (if $revision == "" then null else $revision end), propuesto_el: $t}' |
    base64 -w0)
  args=(-X PUT "repos/$INFRA/contents/canales/$slug.json" -f "message=canales: $slug a $corto ($canal)"
    -f "content=$contenido" -f "branch=$rama")
  [[ -z $previo ]] || args+=(-f "sha=$previo")
  if ! gh_api "${args[@]}" --silent > /dev/null 2>&1; then
    echo "CANAL_FALLO slug=$slug etapa=archivo"
    return 1
  fi
  cuerpo="El canal $canal de $repo tiene un digest firmado distinto del desplegado en la isla $slug."$'\n\n'
  cuerpo+="- digest: $digest"$'\n'"- revisión: ${revision:-sin etiqueta de revisión en la imagen}"$'\n\n'
  cuerpo+="Este PR no despliega nada. Tras revisarlo y fusionarlo, despliega una persona con isla-desplegar <etiqueta>"
  cuerpo+=" (que vuelve a verificar la firma y la atestación)."
  url=$(gh_api -X POST "repos/$INFRA/pulls" -f "title=canales: $slug a $corto ($canal)" -f "head=$rama" \
    -f "base=$BASE" -f "body=$cuerpo" --jq .html_url 2>/dev/null) || url=""
  if [[ ! $url =~ ^https://github\.com/[A-Za-z0-9_./-]{1,200}$ ]]; then
    echo "CANAL_FALLO slug=$slug etapa=pr"
    return 1
  fi
  echo "CANAL_PR_ABIERTO slug=$slug digest=$digest url=$url"
}

islas=0 fallos=0
# El archivo va por el descriptor 3: ni runuser ni gh heredan la lista por stdin.
while read -r slug uid canal repo resto <&3; do
  [[ -z $slug || $slug == \#* ]] && continue
  [[ -z ${resto:-} && $slug =~ ^[a-z][a-z0-9]{2,19}$ && $uid =~ ^[0-9]{4,5}$ && $canal =~ ^(estable|adelantado)$ &&
    $repo =~ ^[A-Za-z0-9-]{1,39}/[A-Za-z0-9_.-]{1,100}$ ]] || error "línea inválida en $CONF: $slug"
  islas=$((islas + 1))
  medida=$(medir "$slug" "$uid" < /dev/null 3<&-) || medida=""
  campos=$(jq -r --arg s "$slug" --arg c "$canal" --arg r "$repo" 'select(type == "object" and .slug == $s
    and .canal == $c and .repo == $r) | [.digest, .revision, .desplegado] | join("|")' <<<"$medida" 2>/dev/null) ||
    campos=""
  IFS='|' read -r digest revision desplegado sobra <<<"$campos"
  if [[ -n ${sobra:-} || ! ${digest:-} =~ ^sha256:[0-9a-f]{64}$ || ! ${revision:-} =~ ^([0-9a-f]{40})?$ ||
    ! ${desplegado:-} =~ ^(sha256:[0-9a-f]{64}|-)$ ]]; then
    echo "CANAL_FALLO slug=$slug etapa=medir"
    fallos=$((fallos + 1))
    continue
  fi
  if [[ $digest == "$desplegado" ]]; then
    echo "CANAL_AL_DIA slug=$slug canal=$canal"
    continue
  fi
  if [[ $(head -c 100 -- "$ESTADO/$slug.propuesto" 2>/dev/null | head -n 1) == "$digest" ]]; then
    echo "CANAL_YA_PROPUESTO slug=$slug digest=$digest"
    continue
  fi
  if abrir_pr "$slug" "$canal" "$repo" "$digest" "$revision"; then
    printf '%s\n' "$digest" > "$ESTADO/$slug.propuesto.tmp" &&
      mv -f -- "$ESTADO/$slug.propuesto.tmp" "$ESTADO/$slug.propuesto"
  else
    fallos=$((fallos + 1))
  fi
done 3< "$CONF"

if ((fallos > 0)); then
  echo "CANALES_PROBLEMAS n=$fallos"
  exit 1
fi
echo "CANALES_OK n=$islas"
```

**Verificación**

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 4 --rojo 'bats tests/islas-canales.bats'`
   → falla (los scripts no existen: código 127).
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 4 'bats tests/islas-canales.bats tests/isla-desplegar.bats tests/isla-desplegar-firma.bats'`
   → salida 0 (`islas-canales.bats` 15 ok).
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 4 'shellcheck roles/islas/files/isla-canal roles/islas/files/islas-canales tests/stubs/islas-canales-runuser tests/stubs/islas-canales-gh'`
   → salida 0.

**Criterios de aceptación:** los tres en verde; en el log del stub el token nunca aparece (ni el del archivo ni un
`GH_TOKEN` heredado) y toda llamada a `gh` lleva `token=si`.

## Tarea 5: el rol instala el timer de canales; Makefile, `islas_firma_saltar` de Contabo y README

**Archivos**

- Crear `roles/islas/tasks/canales.yml`, `roles/islas/templates/canales.conf.j2`,
  `roles/islas/templates/islas-canales.service.j2`, `roles/islas/templates/islas-canales.timer.j2` y
  `tests/islas-canales-rol.bats`.
- Modificar `roles/islas/defaults/main.yml`, `roles/islas/tasks/validar.yml`, `roles/islas/tasks/main.yml`,
  `Makefile`, `group_vars/contabo/vars.yml` y `README.md`.

**Contrato**

- `islas_canales_activo: false` por omisión. Apagado: los scripts se instalan igual (son inertes), no se pide token y
  se retiran timer, servicio y token si existían. Encendido: exige `/usr/local/bin/gh`, el token en sops
  (`^[A-Za-z0-9_]{20,255}$`, comprobado con `fail` de mensaje fijo y `no_log: true`), y crea
  `/etc/islas/canales` y `/var/lib/islas-canales` (root 0700), `/etc/islas/canales/gh-token` (root 0600, `no_log`,
  `diff: false`), `/etc/islas/canales.conf` (0644, sin secretos) y `islas-canales.{service,timer}`.
- `canales.conf` solo lista las islas que **no** están en `islas_firma_saltar`.
- `group_vars/contabo/vars.yml` gana el mapa `islas_firma_saltar` (portal, control y calify) como variable de primer
  nivel, **encima** del bloque de comentario «# --- Hefesto: isla del Public Lead Finder»; no se toca `islas_lista`
  ni ninguna otra línea. No se enciende `islas_canales_activo`.
- **La fecha `hasta` de las tres es el día del commit más 30 días.** El diff de abajo trae `2026-12-29` (commit del
  29-nov); si commiteas otro día, calcula `date -d '+30 days' +%F` y usa ese valor en las tres. Lo comprueba el test
  «la excepción de firma vence 30 días después del commit que la escribió», que **se salta mientras el cambio no
  esté en un commit**: vuelve a correr el bats después de commitear y registra esa corrida.
- `Makefile`: `isla-canal` e `islas-canales` entran en `SCRIPTS_SH` (los stubs ya entran por el comodín).
- README: una fila en «Qué crea por isla» y la sección «### Firma, smoke y canales» antes de «### Retirar una isla».
  `docs/runbook-isla-calify.md` no se toca.

**Test (rojo primero).** `tests/islas-canales-rol.bats`, completo:

```bash
#!/usr/bin/env bats
# Rol islas: timer de canales (plan desplegar-firma-canales, tarea 5; spec desplegar §4.5). Apagado por omisión; al
# encenderlo exige el token en sops (solo contents + pull-requests), que llega como archivo 0600 de root y nunca aparece
# en una unidad, en el log ni en la lista. Ansible en local (tests/render), nunca contra el servidor. Mismo patrón que
# tests/islas-ghcr-validar.bats.
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/islas"
RELLENO=$(printf 'x%.0s' {1..48})
FALSO="github_pat_$(printf 'F%.0s' {1..40})"
ISLA='{"slug":"calify","entrada":"borde","uid":2110,"puerto":18010,"subred":"10.210.10.0/24","dominio":"api.calify.test","repo":"buguenocesar92/calify-fit-api","recursos":{"cpus":2,"memoria":"3G","pids":2048}}'
PORTAL='{"slug":"portal","entrada":"borde","uid":2101,"puerto":18001,"subred":"10.210.1.0/24","dominio":"portal.calify.test","repo":"buguenocesar92/hefesto-portal","canal":"adelantado","recursos":{"cpus":2,"memoria":"3G","pids":2048}}'
SECRETOS="{\"calify\":{\"DB_PASSWORD\":\"db$RELLENO\",\"DB_ROOT_PASSWORD\":\"root$RELLENO\",\"REDIS_PASSWORD\":\"redis$RELLENO\",\"APP_KEY\":\"app$RELLENO\"}}"

validar() {
  ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" \
    -e "tareas=$R/tasks/validar.yml" \
    -e "@$R/defaults/main.yml" \
    -e islas_activo=true \
    -e "{\"islas_lista\":[$ISLA]}" \
    -e "{\"islas_secretos\":$SECRETOS}" "$@" </dev/null 2>&1
}

@test "defaults: el timer de canales viene apagado y apunta a infra-contabo, rama main, cada hora" {
  grep -qx 'islas_canales_activo: false' "$R/defaults/main.yml"
  grep -qx 'islas_canales_repo: buguenocesar92/infra-contabo' "$R/defaults/main.yml"
  grep -qx 'islas_canales_base: main' "$R/defaults/main.yml"
  grep -qx 'islas_canales_calendario: hourly' "$R/defaults/main.yml"
  # El token nunca tiene valor por omisión ni vive fuera de sops.
  [ "$(grep -c '^islas_canales_gh_token' "$R/defaults/main.yml" "$RAIZ/group_vars/contabo/vars.yml" | grep -vc ':0$')" -eq 0 ]
}

@test "validar: apagado no pide token; encendido lo exige en sops y nunca lo imprime" {
  run validar
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  run validar -e '{"islas_canales_activo":true}'
  [ "$status" -ne 0 ]
  [[ "$output" == *"falta islas_canales_gh_token en sops"* ]]
  run validar -e '{"islas_canales_activo":true}' -e "islas_canales_gh_token=$FALSO"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" != *"$FALSO"* ]]
  local malo
  for malo in '' 'corto' "$FALSO con-espacio" "$FALSO;id"; do
    run validar -e '{"islas_canales_activo":true}' -e "{\"islas_canales_gh_token\":\"$malo\"}"
    [ "$status" -ne 0 ] || { echo "pasó: $malo"; false; }
    [[ "$output" != *"$FALSO"* ]]
  done
}

@test "validar: repo, rama base o calendario fuera de forma se rechazan" {
  local v
  for v in 'islas_canales_activo=si' 'islas_canales_repo=sin-barra' 'islas_canales_repo=a/b;id' 'islas_canales_base=../main' \
    'islas_canales_base=-x' 'islas_canales_calendario=hourly;id'; do
    run validar -e "$v"
    [ "$status" -ne 0 ] || { echo "pasó: $v"; false; }
    [[ "$output" == *ISLAS_CANALES* ]] || { echo "sin ISLAS_CANALES: $v"; false; }
  done
}

@test "canales.conf: una línea «slug uid canal repo» por isla con imagen firmada; las de islas_firma_saltar no van" {
  renderizar roles/islas/templates/canales.conf.j2 "$BATS_TEST_TMPDIR/canales.conf" \
    -e "@$R/defaults/main.yml" -e "{\"islas_lista\":[$ISLA,$PORTAL]}" -i localhost,
  [ "$(grep -v '^#' "$BATS_TEST_TMPDIR/canales.conf")" = \
    "calify 2110 estable buguenocesar92/calify-fit-api
portal 2101 adelantado buguenocesar92/hefesto-portal" ]
  renderizar roles/islas/templates/canales.conf.j2 "$BATS_TEST_TMPDIR/canales.conf" \
    -e "@$R/defaults/main.yml" -e "{\"islas_lista\":[$ISLA,$PORTAL]}" \
    -e '{"islas_firma_saltar":{"calify":{"hasta":"2026-12-29","motivo":"construye su imagen en la isla"}}}' -i localhost,
  [ "$(grep -v '^#' "$BATS_TEST_TMPDIR/canales.conf")" = "portal 2101 adelantado buguenocesar92/hefesto-portal" ]
}

@test "canales.conf renderizado lo acepta islas-canales tal cual (contrato rol ↔ script)" {
  renderizar roles/islas/templates/canales.conf.j2 "$BATS_TEST_TMPDIR/canales.conf" \
    -e "@$R/defaults/main.yml" -e "{\"islas_lista\":[$ISLA]}" -i localhost,
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log" STUB_DIR="$BATS_TEST_TMPDIR/stub"
  export ISLAS_CANALES_CONF="$BATS_TEST_TMPDIR/canales.conf" ISLAS_CANALES_TOKEN="$BATS_TEST_TMPDIR/gh-token"
  export ISLAS_CANALES_ESTADO="$BATS_TEST_TMPDIR/islas-canales" ISLAS_CANALES_REPO=buguenocesar92/infra-contabo
  export GH_BIN="$RAIZ/tests/stubs/islas-canales-gh" RUNUSER_BIN="$RAIZ/tests/stubs/islas-canales-runuser"
  mkdir -p "$STUB_DIR"
  : > "$STUB_LOG"
  printf '%s\n' "$FALSO" > "$ISLAS_CANALES_TOKEN"
  local d="sha256:$(printf 'a%.0s' {1..64})"
  printf '{"slug":"calify","canal":"estable","repo":"buguenocesar92/calify-fit-api","digest":"%s","revision":"","desplegado":"%s"}\n' \
    "$d" "$d" > "$STUB_DIR/medida-calify"
  run "$R/files/islas-canales"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "${lines[0]}" = "CANAL_AL_DIA slug=calify canal=estable" ]
}

@test "unidades: el servicio es de root, de un disparo, sin el token; el timer usa el calendario y persiste" {
  renderizar roles/islas/templates/islas-canales.service.j2 "$BATS_TEST_TMPDIR/s" -e "@$R/defaults/main.yml" -i localhost,
  renderizar roles/islas/templates/islas-canales.timer.j2 "$BATS_TEST_TMPDIR/t" -e "@$R/defaults/main.yml" -i localhost,
  grep -qx 'Type=oneshot' "$BATS_TEST_TMPDIR/s"
  grep -qx 'ExecStart=/usr/local/sbin/islas-canales' "$BATS_TEST_TMPDIR/s"
  grep -qx 'Environment=ISLAS_CANALES_REPO=buguenocesar92/infra-contabo' "$BATS_TEST_TMPDIR/s"
  grep -qx 'Environment=ISLAS_CANALES_BASE=main' "$BATS_TEST_TMPDIR/s"
  grep -qx 'Environment=ISLAS_RAIZ=/srv/islas' "$BATS_TEST_TMPDIR/s"
  [ "$(grep -ci 'token\|User=' "$BATS_TEST_TMPDIR/s")" -eq 0 ]
  grep -qx 'OnCalendar=hourly' "$BATS_TEST_TMPDIR/t"
  grep -qx 'Persistent=true' "$BATS_TEST_TMPDIR/t"
  grep -qx 'WantedBy=timers.target' "$BATS_TEST_TMPDIR/t"
}

@test "rol: el token va a un archivo 0600 de root sin log ni diff, y todo el encendido depende de islas_canales_activo" {
  run tarea roles/islas/tasks/canales.yml "Token de GitHub del timer de canales (solo contents y pull-requests)"
  [[ "$output" == *'"dest": "/etc/islas/canales/gh-token"'* ]]
  [[ "$output" == *'"mode": "0600"'* && "$output" == *'"owner": "root"'* ]]
  [[ "$output" == *'"no_log": true'* && "$output" == *'"diff": false'* ]]
  run tarea roles/islas/tasks/canales.yml "Encender el timer de canales"
  [[ "$output" == *'"when": "islas_canales_activo | bool"'* ]]
  [[ "$output" == *'"name": "Exigir gh para el timer de canales"'* ]]
  [[ "$output" == *'"name": "islas-canales.timer"'* ]]
  run tarea roles/islas/tasks/canales.yml "Directorios del timer de canales (solo root)"
  [[ "$output" == *'"mode": "0700"'* && "$output" == *'/etc/islas/canales'* && "$output" == *'/var/lib/islas-canales'* ]]
  run tarea roles/islas/tasks/canales.yml "Instalar isla-canal e islas-canales"
  [[ "$output" == *'"isla-canal"'* && "$output" == *'"islas-canales"'* && "$output" == *'"mode": "0755"'* ]]
  run tarea roles/islas/tasks/main.yml "Timer de canales de las islas"
  [[ "$output" == *'"ansible.builtin.include_tasks": "canales.yml"'* ]]
}

@test "rol: apagado retira el timer, el servicio y el token" {
  run tarea roles/islas/tasks/canales.yml "Apagar el timer de canales"
  [[ "$output" == *'"when": "not (islas_canales_activo | bool)"'* ]]
  [[ "$output" == *'"enabled": false'* && "$output" == *'"state": "stopped"'* ]]
  run tarea roles/islas/tasks/canales.yml "Retirar el timer y el token de canales"
  [[ "$output" == *'"state": "absent"'* ]]
  [[ "$output" == *'/etc/systemd/system/islas-canales.timer'* && "$output" == *'/etc/systemd/system/islas-canales.service'* ]]
  [[ "$output" == *'/etc/islas/canales/gh-token'* ]]
}

@test "Contabo: portal, control y calify saltan la firma con una excepción que vence, y el timer sigue apagado" {
  run python3 -I -c 'import sys, re, yaml, datetime
v = yaml.safe_load(open(sys.argv[1]))
e = v["islas_firma_saltar"]
assert sorted(e) == ["calify", "control", "portal"] == sorted(i["slug"] for i in v["islas_lista"]), sorted(e)
for slug, x in e.items():
    assert sorted(x) == ["hasta", "motivo"], (slug, sorted(x))
    assert isinstance(x["hasta"], str) and re.fullmatch(r"20\d\d-\d\d-\d\d", x["hasta"]), (slug, x["hasta"])
    datetime.date.fromisoformat(x["hasta"])
    assert 5 <= len(x["motivo"]) <= 120, slug
assert len({x["hasta"] for x in e.values()}) == 1, "las tres vencen el mismo día"
assert v.get("islas_canales_activo", False) is False
print("ok", next(iter(e.values()))["hasta"])' "$RAIZ/group_vars/contabo/vars.yml"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == "ok 20"* ]]
}

@test "Contabo: la excepción de firma vence 30 días después del commit que la escribió" {
  # Solo se puede comprobar con el commit hecho y con historia completa: antes de commitear, o en un clon superficial
  # (donde el último commit parece haber escrito todo), este test se salta. El commit que cuenta es el último que tocó
  # una fecha `hasta`: renovar la excepción también es por 30 días.
  local commit dia hasta
  [ "$(git -C "$RAIZ" rev-parse --is-shallow-repository 2>/dev/null)" = false ] || skip "sin historia de git completa"
  commit=$(git -C "$RAIZ" log -1 --format=%H -G'hasta: "20[0-9]{2}-' -- group_vars/contabo/vars.yml 2>/dev/null || true)
  [ -n "$commit" ] || skip "islas_firma_saltar todavía no está en un commit"
  dia=$(git -C "$RAIZ" show -s --format=%cs "$commit")
  hasta=$(python3 -I -c 'import sys, yaml; print(yaml.safe_load(open(sys.argv[1]))["islas_firma_saltar"]["calify"]["hasta"])' \
    "$RAIZ/group_vars/contabo/vars.yml")
  [ "$hasta" = "$(date -d "$dia +30 days" +%F)" ] || { echo "commit $dia, hasta $hasta"; false; }
}

@test "Makefile y README: los scripts nuevos pasan por shellcheck y la firma, el smoke y los canales están documentados" {
  grep -q 'roles/islas/files/isla-canal roles/islas/files/islas-canales' "$RAIZ/Makefile"
  local t
  for t in '### Firma, smoke y canales' 'islas_firma_saltar' 'motivo=excepcion_vencida' 'cosign verify-attestation --type cyclonedx' \
    'imagen\.yml@refs/heads/main' 'refs/heads/develop' '/var/lib/hefesto-estado/<slug>/smoke.json' 'islas_canales_gh_token' \
    'canales/<slug>.json' 'Nunca despliega' 'org.opencontainers.image.revision' 'etapa=firma' 'etapa=smoke'; do
    grep -qF -- "$t" "$RAIZ/README.md" || { echo "falta en README: $t"; false; }
  done
}
```

**Implementación de referencia.** `roles/islas/tasks/canales.yml`:

```yaml
# Timer de canales (spec desplegar §4.5). isla-canal mide como la isla; islas-canales (root) abre el PR con un token de
# GitHub de solo contents + pull-requests de islas_canales_repo, que vive en sops y llega como archivo 0600 de root:
# nunca en un argumento, en una unidad ni en el log. Apagado (islas_canales_activo: false) se retiran timer y token.
- name: Instalar isla-canal e islas-canales
  ansible.builtin.copy:
    src: "{{ islas_programa }}"
    dest: "/usr/local/sbin/{{ islas_programa }}"
    owner: root
    group: root
    mode: "0755"
  loop: [isla-canal, islas-canales]
  loop_control:
    loop_var: islas_programa

- name: Encender el timer de canales
  when: islas_canales_activo | bool
  block:
    - name: Ver si gh está instalado (lo instala el rol islas-hermes)
      ansible.builtin.stat:
        path: /usr/local/bin/gh
      register: islas_canales_gh

    - name: Exigir gh para el timer de canales
      ansible.builtin.assert:
        that: islas_canales_gh.stat.exists | default(false)
        fail_msg: >-
          ISLAS_CANALES: falta /usr/local/bin/gh (lo instala el rol islas-hermes, verificado por sha256). Sin gh no se
          enciende islas_canales_activo.
        quiet: true
      when: not ansible_check_mode

    - name: Directorios del timer de canales (solo root)
      ansible.builtin.file:
        path: "{{ islas_dir }}"
        state: directory
        owner: root
        group: root
        mode: "0700"
      loop: [/etc/islas/canales, /var/lib/islas-canales]
      loop_control:
        loop_var: islas_dir

    - name: Token de GitHub del timer de canales (solo contents y pull-requests)
      ansible.builtin.copy:
        content: "{{ islas_canales_gh_token }}\n"
        dest: /etc/islas/canales/gh-token
        owner: root
        group: root
        mode: "0600"
      no_log: true
      diff: false

    - name: Lista de islas para islas-canales (slug uid canal repo)
      ansible.builtin.template:
        src: canales.conf.j2
        dest: /etc/islas/canales.conf
        owner: root
        group: root
        mode: "0644"

    - name: Instalar el timer de canales
      ansible.builtin.template:
        src: "islas-canales.{{ islas_tipo }}.j2"
        dest: "/etc/systemd/system/islas-canales.{{ islas_tipo }}"
        owner: root
        group: root
        mode: "0644"
      loop: [service, timer]
      loop_control:
        loop_var: islas_tipo
      register: islas_canales_unidades

    - name: Recargar systemd por el timer de canales
      ansible.builtin.systemd_service:
        daemon_reload: true
      when: islas_canales_unidades is changed

    - name: Habilitar el timer de canales
      ansible.builtin.systemd_service:
        name: islas-canales.timer
        enabled: true
        state: started
      ignore_errors: "{{ ansible_check_mode }}"

- name: Apagar el timer de canales
  when: not (islas_canales_activo | bool)
  block:
    - name: Ver si el timer de canales estaba instalado
      ansible.builtin.stat:
        path: /etc/systemd/system/islas-canales.timer
      register: islas_canales_timer

    - name: Parar y deshabilitar el timer de canales
      ansible.builtin.systemd_service:
        name: islas-canales.timer
        enabled: false
        state: stopped
      when: islas_canales_timer.stat.exists | default(false) and not ansible_check_mode

    - name: Retirar el timer y el token de canales
      ansible.builtin.file:
        path: "{{ islas_ruta }}"
        state: absent
      loop:
        - /etc/systemd/system/islas-canales.timer
        - /etc/systemd/system/islas-canales.service
        - /etc/islas/canales/gh-token
      loop_control:
        loop_var: islas_ruta
      register: islas_canales_retiro

    - name: Recargar systemd tras retirar el timer de canales
      ansible.builtin.systemd_service:
        daemon_reload: true
      when: islas_canales_retiro is changed and not ansible_check_mode
```

`roles/islas/templates/canales.conf.j2`:

```jinja
# Gestionado por Ansible (infra-contabo, rol islas). Lo lee islas-canales: slug uid canal repo
# Solo las islas con imagen firmada (las de islas_firma_saltar no tienen canal que medir).
{% for i in islas_lista if i.slug not in islas_firma_saltar %}
{{ i.slug }} {{ i.uid }} {{ i.canal | default('estable') }} {{ i.repo }}
{% endfor %}
```

`roles/islas/templates/islas-canales.service.j2`:

```ini
# Gestionado por Ansible (infra-contabo, rol islas). Timer de canales: compara el último digest firmado del canal de
# cada isla con el desplegado y abre un PR de actualización en {{ islas_canales_repo }}. Nunca despliega.
[Unit]
Description=Canales de las islas (PR de actualización, nunca despliega)
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
Environment=ISLAS_CANALES_REPO={{ islas_canales_repo }}
Environment=ISLAS_CANALES_BASE={{ islas_canales_base }}
Environment=ISLAS_RAIZ={{ islas_raiz }}
ExecStart=/usr/local/sbin/islas-canales
TimeoutStartSec=3600
UMask=0077
PrivateTmp=yes
```

`roles/islas/templates/islas-canales.timer.j2`:

```ini
# Gestionado por Ansible (infra-contabo, rol islas).
[Unit]
Description=Canales de las islas (cada hora)

[Timer]
OnCalendar={{ islas_canales_calendario }}
RandomizedDelaySec=10m
Persistent=true

[Install]
WantedBy=timers.target
```

`roles/islas/defaults/main.yml` (al final, tras lo de la tarea 3):

```diff
--- a/roles/islas/defaults/main.yml
+++ b/roles/islas/defaults/main.yml
@@ -232,3 +232,12 @@
 # Campos opcionales por isla: canal: estable | adelantado (estable por omisión) y
 # smoke: {cmd: <comando sin shell>, servicio: <servicio del compose, app por omisión>, compose: [<archivo>, …]}.
 # smoke NO va en env (las claves ISLA_* las pone el rol): llega a isla-desplegar por desplegar.json.
+
+# Timer de canales (apagado por omisión): islas-canales compara cada hora el último digest FIRMADO del canal de cada
+# isla (etiqueta estable | adelantado en GHCR) con el desplegado y, si difieren, abre un PR en islas_canales_repo con
+# canales/<slug>.json. Nunca despliega. Necesita gh en /usr/local/bin/gh (lo instala el rol islas-hermes) y, en sops,
+# islas_canales_gh_token: un token de GitHub de grano fino SOLO de ese repo con contents y pull-requests de escritura.
+islas_canales_activo: false
+islas_canales_repo: buguenocesar92/infra-contabo
+islas_canales_base: main
+islas_canales_calendario: hourly
```

`roles/islas/tasks/validar.yml` (diff contra el resultado de la tarea 3):

```diff
--- a/roles/islas/tasks/validar.yml
+++ b/roles/islas/tasks/validar.yml
@@ -88,6 +88,35 @@
     re_fecha: '^20[0-9]{2}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$'
     re_motivo: '^[A-Za-z0-9áéíóúñÁÉÍÓÚÑ ,.:;()_/-]{5,120}$'
 
+# Timer de canales: el repo y la rama base terminan en argumentos de gh; el token solo se comprueba que exista (fail
+# con mensaje fijo y no_log: un assert fallido mostraría el valor).
+- name: Validar el timer de canales
+  ansible.builtin.assert:
+    that:
+      - islas_canales_activo is boolean
+      - islas_canales_repo is string
+      - islas_canales_repo is match('^[A-Za-z0-9-]{1,39}/[A-Za-z0-9_.-]{1,100}$')
+      - islas_canales_base is string
+      - islas_canales_base is match('^[A-Za-z0-9][A-Za-z0-9._/-]{0,99}$')
+      - "'..' not in islas_canales_base"
+      - islas_canales_calendario is string
+      - islas_canales_calendario is match('^[A-Za-z0-9*:/, ._~-]{1,60}$')
+    fail_msg: >-
+      ISLAS_CANALES: islas_canales_activo es booleano, islas_canales_repo es dueño/nombre, islas_canales_base una rama
+      e islas_canales_calendario un OnCalendar de systemd.
+    quiet: true
+
+- name: Exigir en sops el token de GitHub del timer de canales
+  ansible.builtin.fail:
+    msg: >-
+      ISLAS_CANALES: falta islas_canales_gh_token en sops (token de grano fino SOLO de {{ islas_canales_repo }} con
+      contents y pull-requests de escritura), está vacío o trae espacios o saltos de línea.
+  when:
+    - islas_canales_activo | bool
+    - islas_canales_gh_token is not defined or islas_canales_gh_token is not string
+      or islas_canales_gh_token is not match('^[A-Za-z0-9_]{20,255}$')
+  no_log: true
+
 - name: Validar canal y smoke de cada isla (opcionales)
   ansible.builtin.assert:
     that:
```

`roles/islas/tasks/main.yml` (diff contra el resultado de la tarea 3):

```diff
--- a/roles/islas/tasks/main.yml
+++ b/roles/islas/tasks/main.yml
@@ -295,6 +295,10 @@
         state: started
       ignore_errors: "{{ ansible_check_mode }}"
 
+    # --- canales: PR de actualización cuando el canal de una isla va por delante (nunca despliega) -----------------
+    - name: Timer de canales de las islas
+      ansible.builtin.include_tasks: canales.yml
+
     # --- DNS y llaves de despliegue: lo que hace el operador -----------------------------------------------------
     - name: Directorio local de la especificación DNS (git-ignorado)
       ansible.builtin.file:
```

`Makefile`:

```diff
--- a/Makefile
+++ b/Makefile
@@ -78,7 +78,7 @@
 	roles/tenants_host/files/hefesto-despachador-pki roles/tenants_host/files/hefesto-odoo-info roles/tenants_host/files/hefesto-deriva roles/tenants_host/files/hefesto-trabajos-purgar \
 	roles/tenants_host/files/acciones.sh roles/tenants_host/files/acciones/* \
 	roles/islas/files/islas-caddy roles/islas/files/islas-vigia roles/islas/files/isla-limpieza roles/islas/files/isla-desplegar \
-	roles/islas/files/isla-ghcr-login \
+	roles/islas/files/isla-ghcr-login roles/islas/files/isla-canal roles/islas/files/islas-canales \
 	roles/islas-hermes/files/hermes-estado roles/islas-hermes/files/hermes-estado-lanzador \
 	roles/islas-hermes/files/hermes-gh roles/islas-hermes/files/hermes-gh-lanzador \
 	tests/servidor/*.sh $(filter-out %.env,$(wildcard tests/stubs/*)))
```

`group_vars/contabo/vars.yml`:

```diff
--- a/group_vars/contabo/vars.yml
+++ b/group_vars/contabo/vars.yml
@@ -44,6 +44,16 @@
 # otra IP sale al momento.
 alertas_envio_login_diferido_redes: ["10.77.0.0/24"]
 
+# Firma de la imagen (spec desplegar §4.5): portal, control y calify todavía construyen su imagen en la isla (build: en
+# su compose) y no publican una imagen firmada. Excepción de TRANSICIÓN, con vencimiento: hasta esa fecha
+# isla-desplegar salta la verificación de cosign y alerta en cada despliegue (ISLA_FIRMA_SALTADA); desde el día
+# siguiente falla cerrado (etapa=firma motivo=excepcion_vencida). Una isla sale del mapa cuando su repo publica la
+# imagen firmada (workflow imagen.yml). Una isla nueva NO entra aquí: sin firma válida no se despliega.
+islas_firma_saltar:
+  portal: {hasta: "2026-12-29", motivo: "construye su imagen en la isla; falta imagen.yml en hefesto-portal"}
+  control: {hasta: "2026-12-29", motivo: "construye su imagen en la isla; falta imagen.yml en hefesto-registro"}
+  calify: {hasta: "2026-12-29", motivo: "construye su imagen en la isla; falta imagen.yml en calify-fit-api"}
+
 # --- Hefesto: isla del Public Lead Finder (docs/dominio-hefesto-studio.md; docs/lista-produccion-hefesto.md) ----------
 # Islas portal, control y leadfinder. Secretos de la isla en
 # secretos.sops.yaml (islas_secretos.leadfinder; make isla-secretos ISLA=leadfinder). Nada de esto se aplica solo:
```

`README.md`:

```diff
--- a/README.md
+++ b/README.md
@@ -1440,6 +1440,7 @@
 | Runner de GitHub | Binario oficial fijado (versión + sha256). Unidad **de usuario** `actions-runner.service` con `DOCKER_HOST=unix:///run/user/%U/docker.sock` y `PATH=/usr/local/bin:/usr/bin:/bin` (con rootless el socket no es `/var/run/docker.sock`, y `run.sh` no lee el `.env` del runner). Etiquetas `self-hosted, Linux, X64, isla-<slug>` (+ `runner_labels`). **Opcional por isla** (`runner: false`): la isla no lo desempaqueta, no lo registra y no lo deja vivo (si venía de antes, se para, se deshabilita y se borra su unidad). |
 | Limpieza | Timer de usuario semanal: conserva las 3 imágenes más recientes por repositorio (rollback) y purga colgantes y caché de build. |
 | Despliegue | `/usr/local/sbin/isla-desplegar <etiqueta>` (lo corre la isla, nunca root): antes de bajar nada, cada archivo de `secrets:` del compose existe y no está vacío (si no, `DESPLIEGUE_FALLIDO … etapa=secretos faltan=<consumidor/archivo,…>`); pull de una etiqueta inmutable, `up -d --wait --no-build`, `/readyz` de cada servicio durante una ventana (90 s cada 10 s) y, si algo falla, vuelta a la etiqueta anterior. Avisa `ISLA_DESPLIEGUE_*` (inmediata) por el buzón `/var/lib/islas-buzon/<slug>` que islas-vigia pasa al log de alertas. **No revierte migraciones** de base de datos. |
+| Firma, smoke y canales | Antes de levantar, `cosign verify` + atestación CycloneDX de la imagen por digest (salvo `islas_firma_saltar`); tras `/readyz`, el smoke del campo `smoke`; un timer abre un PR cuando el canal va por delante. Ver «Firma, smoke y canales». |
 | Archivos del home | Root **nunca** escribe ni lee dentro de `/srv/islas/<slug>` (la isla puede cambiar cualquier cosa de ahí por un enlace simbólico, y root lo seguiría: un `chown` de `/usr/local/sbin` o una lectura de `/etc/shadow` en el apply siguiente). Root los prepara en `/var/lib/islas-preparado/<slug>/` (root:isla 0750/0640; fuera de `/etc`, que va al respaldo del servidor) y la isla los copia a su home (`become_user`; `cmp` + `install`). Directorios, runner (tar como la isla) y la llave pública, igual. |
 | Borde | Bloque de Caddy en `/etc/islas/caddy/<slug>.caddy`, aplicado al Caddyfile de vps-ingress (abajo). |
 | Entrada | Obligatoria: `entrada: borde` (bloque de Caddy, regla ufw y DNS para su dominio) o `entrada: tunel` (su web no pasa por el borde: la API entra por un Cloudflare Tunnel saliente desde la isla; sus puertos extra, como un admin `solo_vpn`, siguen en el borde). Una isla `borde` puede declarar además `tunel_previo: true`: levanta ya su túnel (imagen y token como archivo) sin dejar de publicarse por el borde, para probar la API por el túnel antes de cortar el borde (`docs/runbook-isla-portal-tunel.md`). |
@@ -1761,6 +1762,54 @@
 Gateway `hefesto-gw` delante de la app de una isla (apagado por omisión) y diagnóstico con `make doctor`:
 [`docs/runbook-v6-doctor-gw.md`](docs/runbook-v6-doctor-gw.md).
 
+### Firma, smoke y canales
+
+`isla-desplegar` no levanta una imagen que no pueda verificar (spec `docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md`, §4.5 y §4.3.2).
+
+- **Firma (paso 0b).** Antes de levantar baja `ghcr.io/<repo de la isla>:<etiqueta>`, toma su digest y corre
+  `cosign verify` (keyless) y `cosign verify-attestation --type cyclonedx` contra `ghcr.io/<repo>@<digest>`. La
+  identidad exigida es `^https://github\.com/<cuenta>/<repo>/\.github/workflows/imagen\.yml@refs/heads/main$` en el canal
+  `estable` y la misma con `refs/heads/develop` en el `adelantado` (campo opcional `canal` de la isla), con emisor
+  `https://token.actions.githubusercontent.com`. Solo entonces le pone la etiqueta local `<slug>-app:<etiqueta>`, que es
+  la que usa el compose (`build:` + `up --no-build`; el `pull --ignore-buildable` sigue bajando las demás imágenes).
+  Sin firma o sin atestación válidas: `DESPLIEGUE_FALLIDO … etapa=firma` o `etapa=atestacion`, nada se levanta y lo que
+  corría sigue corriendo. cosign se instala fijado por versión y sha256 (`islas_cosign_version`).
+- **Islas sin imagen firmada: excepción con vencimiento.** Solo saltan la verificación las que se nombran en
+  `islas_firma_saltar`, un mapa `{<slug>: {hasta: "AAAA-MM-DD", motivo}}` en `group_vars/<servidor>/vars.yml` (hoy
+  portal, control y calify, que construyen su imagen en la isla). Es de transición: pasado `hasta`, la isla falla
+  cerrado con `DESPLIEGUE_FALLIDO … etapa=firma motivo=excepcion_vencida` hasta que publique su imagen firmada o
+  alguien renueve la fecha en un PR. Con la firma exigida, además, el compose tiene que levantar exactamente
+  `<slug>-app:<etiqueta>` en los servicios que se sondean y en el del smoke (`etapa=configuracion` si no). El salto
+  queda en `~/.local/state/isla-desplegar/registro.log` (`FIRMA_SALTADA etiqueta=… isla=…`), en `despliegue.json`
+  (`"firma": "saltada"`, `"digest": "-"`) y, en cada despliegue, como alerta `ISLA_FIRMA_SALTADA` por el buzón de la
+  isla (llega al log de alertas). Una isla nueva no entra en la lista.
+- **`desplegar.json` no se puede suplantar.** `isla-desplegar` lo lee solo de
+  `/var/lib/islas-preparado/<slug>/desplegar.json`: ninguna variable de entorno mueve esa ruta (las de test,
+  `ISLA_DESPLEGAR_*_TEST`, exigen `ISLA_DESPLEGAR_MODO_TEST=1` y se rechazan en la copia instalada bajo `/usr/local`).
+  Antes de usarlo exige archivo regular, dueño root, sin escritura de grupo ni de otros y carpeta de root; si no,
+  `DESPLIEGUE_FALLIDO … etapa=configuracion` y nada se despliega.
+- **Smoke (paso 3b).** Campo opcional de la isla `smoke: {cmd, servicio, compose}` (por ejemplo
+  `smoke: {cmd: php artisan smoke, servicio: app}`; `servicio` es `app` por omisión y `compose` los archivos del
+  despliegue). No va en `env` (las claves `ISLA_*` las pone el rol): el rol lo escribe en
+  `/var/lib/islas-preparado/<slug>/desplegar.json` (root:isla 0640), junto con `repo`, `canal` y `firma_saltar`. Tras la
+  ventana de `/readyz` corre `docker compose exec -T <servicio> <cmd>` (sin shell); si sale distinto de 0, vuelve a la
+  etiqueta anterior igual que un `/readyz` fallido (`etapa=smoke`). Sin el campo, el paso se salta. El resultado queda en
+  `/var/lib/hefesto-estado/<slug>/smoke.json` (`{"fuente":"smoke","slug","ok","detalle","medido_el"}`, lo lee el
+  tablero): la carpeta es de root y el archivo de la isla; nunca lleva la salida del smoke, solo el código de salida y
+  el nombre de los chequeos fallidos.
+- **Canales (`islas_canales_activo`, apagado por omisión).** `islas-canales.timer` (root, cada hora) llama a
+  `isla-canal` como cada isla con imagen firmada: baja la etiqueta móvil del canal (`estable` o `adelantado`), verifica
+  firma y atestación de su digest y lo compara con el desplegado (`despliegue.json`). Si difieren, abre un PR en
+  `islas_canales_repo` con `canales/<slug>.json` (`slug`, `canal`, `repo`, `digest`, `revision` = etiqueta
+  `org.opencontainers.image.revision` de la imagen). **Nunca despliega**: el PR lo revisa una persona y después se corre
+  `isla-desplegar <etiqueta>`, que vuelve a verificar. No repite el PR de un digest ya propuesto
+  (`/var/lib/islas-canales/<slug>.propuesto` y la rama `canales/<slug>-<12 hex>`).
+- **Token del timer.** `islas_canales_gh_token` en `secretos.sops.yaml`: un token de GitHub de grano fino **solo** del
+  repo infra-contabo, con `contents` y `pull-requests` de escritura y nada más. Llega al servidor como
+  `/etc/islas/canales/gh-token` (root 0600) y a `gh` por el entorno; nunca va en un argumento, en la unidad ni en el
+  entorno de la isla. Necesita `/usr/local/bin/gh` (lo instala el rol `islas-hermes`). Para encenderlo: cargar el token
+  (`sops edit group_vars/contabo/secretos.sops.yaml`), `islas_canales_activo: true` y `make apply TAGS=islas`. Al apagarlo el rol retira timer y token.
+
 ### Retirar una isla
 
 Sacarla de `islas_lista` y aplicar (`make apply TAGS=firewall,islas` + `make confirmar`) borra su bloque de Caddy
```

**Verificación**

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 5 --rojo 'PATH=/usr/bin:$PATH bats tests/islas-canales-rol.bats'`
   → falla.
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 5 'PATH=/usr/bin:$PATH bats tests/islas-canales-rol.bats tests/islas-desplegar-rol.bats tests/isla-calify.bats tests/documentacion-desfasada.bats'`
   → salida 0 (`islas-canales-rol.bats` 11 ok; el de los 30 días sale «skip» hasta que exista el commit).
   Después del commit de esta tarea, otra vez:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 5 'PATH=/usr/bin:$PATH bats -f "30 días" tests/islas-canales-rol.bats'`
   → 1 ok, sin «skip».
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 5 'uvx --from yamllint yamllint -s roles/islas group_vars/contabo/vars.yml'`
   → salida 0.
4. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 5 'uvx --from ansible-lint ansible-lint roles/islas'`
   → «Passed: 0 failure(s), 0 warning(s)», salida 0.
5. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 5 'make shellcheck'`
   → salida 0.

**Criterios de aceptación:** los cinco en verde; el token no aparece en ninguna plantilla, unidad, lista ni mensaje;
`git diff group_vars/contabo/vars.yml` muestra solo el bloque nuevo de `islas_firma_saltar`.

## Tarea 6: lint, escáneres y suite del carril

Sin archivos nuevos. Corrige lo que salga, solo en archivos de este carril.

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 6 'uvx --from yamllint yamllint -s .'` → salida 0.
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 6 'uvx --from ansible-lint ansible-lint'` → salida 0 (perfil del repo, `.ansible-lint`).
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 6 'make shellcheck'` → salida 0.
4. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 6 'make secretos'` → «no leaks found», salida 0 (gitleaks con `.gitleaks.toml`).
5. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales 6 'PATH=/usr/bin:$PATH bats tests/isla-desplegar.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats tests/islas-desplegar-rol.bats tests/islas-canales.bats tests/islas-canales-rol.bats tests/isla-calify.bats tests/islas.bats tests/islas-runner-opcional.bats tests/islas-ghcr-runbook.bats tests/islas-ghcr-validar.bats tests/islas-ghcr-login.bats tests/documentacion-desfasada.bats tests/estructura.bats tests/separacion-entidades.bats tests/gitleaks.bats'`
   → salida 0. Es larga (`tests/islas.bats` tarda varios minutos): una sola vez, sin anidar `carga-segura`.
6. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales final 'PATH=/usr/bin:$PATH bats tests/isla-desplegar.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats tests/islas-desplegar-rol.bats tests/islas-canales.bats tests/islas-canales-rol.bats && make shellcheck && make secretos'`
   → salida 0 (18 + 19 + 9 + 7 + 15 + 11 ok).
7. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales final 'red-team-fuzzer .'` → salida 0 (salida 1 = hallazgo alto: corregir).
8. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales final 'universal-pattern-detector --with-semgrep .'` → salida 0 (salida 1 = hallazgo alto: corregir).

**Criterios de aceptación:** los ocho en verde en `verificacion.txt`. Si un linter o un escáner marca algo
preexistente fuera de los archivos del carril, no se corrige: se anota en el commit con archivo:línea.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-desplegar-firma-canales`. Antes de empezar:
  `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`.
- TDD por tarea, en orden: escribe el test, corre el rojo, implementa, corre el verde, commitea con
  `git commit --only -- <rutas>`. Nunca `git add -A`, `reset`, `checkout` de archivos ajenos, push ni PR.
- **Cada tarea registra su verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-firma-canales <N> '<comando>'`
  (el rojo con `--rojo`), con el número de la tarea; la última (6) registra además las tres entradas `final`.** Una
  tarea sin una entrada en verde con su número no pasa la compuerta.
- Los tests de este plan van **tal cual**: no cambies una aserción para que pase. Si un test del plan te parece
  mal, detente y dilo en el commit; no lo adaptes.
- Los diffs del plan son contra el estado que deja la tarea anterior. Si un número de línea no calza, ubica el
  bloque por su texto. La implementación de referencia se puede mejorar siempre que los tests y los contratos se
  cumplan.
- En `tests/isla-desplegar.bats` solo cambian `setup()` y `buzon()`. No toques `docs/runbook-isla-calify.md`,
  `docs/islas-calify-ejemplo.yml`, `islas_lista`, `roles/islas-hermes/`, `roles/alertas*`, `.gitleaks.toml` ni
  `secretos.sops.yaml` (prohibido leerlo en claro).
- Nada de `eval`, `sh -c` ni `bash -c` con datos de la isla; nada interpolado sin comillas. El token de GitHub no
  aparece en argv, en la salida, en un log ni en un test (los tests construyen un valor falso con `printf`).
- No cambies `islas_cosign_version` ni sus sha256. No enciendas `islas_canales_activo`. No alargues la excepción de
  firma más allá de 30 días desde el commit ni la conviertas en permanente.
- Ningún test llama a docker, cosign, gh, runuser, systemctl ni a un host real: solo los stubs de `tests/stubs/` y
  `ansible-playbook` en local (`tests/render/`).
- Los bats que renderizan con Ansible van con `PATH=/usr/bin:$PATH`; `yamllint` y `ansible-lint` por `uvx`. No
  repares los venvs de pipx.
- Ya corres dentro de `~/bin/carga-segura`: no lo anides en los comandos de verificación.
- No toques el arnés de revisión (`~/.claude/skills/**`) ni edites este plan.
- Si un comando de verificación no se puede ejecutar por el entorno (no por el código), regístralo igual con
  `verificar.sh` y explica la causa en el commit; no lo saltes en silencio.
- Mensajes de commit en español, con el porqué, sin atribución a IA.

## Fuera de alcance

- El CI de los proyectos generados que firma la imagen y adjunta el SBOM: es el carril `scaffold-firma-imagen` (repo
  hefesto-scaffold, ya aprobado), dependencia de integración de este plan (Diagnóstico 14). Aquí no se toca.
- Llevar `imagen.yml` a los repos de portal, control y calify antes de que venza su excepción, y firmar o publicar la
  imagen del gateway (`<slug>-gateway`), que hoy se construye en la isla sin verificar (Diagnóstico 3).
- Crear el token de GitHub, cargarlo en sops y encender `islas_canales_activo` (lo decide César).
- `make apply`, `make check` o cualquier cosa contra Contabo; publicar ramas o PRs.
- `hefesto desplegar --aplicar/--cortar` y el esquema `isla-v1` (`desplegar-comando`): ese carril lee
  `canales/<slug>.json` y `desplegar.json`; aquí no se toca su código ni `islas/*.yml`.
- El tablero y su smoke horario (`desplegar-tablero-costo`): solo se le deja `smoke.json`.
- Una alerta propia cuando el timer de canales falla (hoy queda en el journal).
- Volver **inmediata** la alerta `ISLA_FIRMA_SALTADA`: llega al log de alertas y a su resumen; `roles/alertas_envio`
  solo trata como inmediatas las `ISLA_DESPLIEGUE_*` y este plan no toca ese rol.
- Impedir que un proceso de la isla corra **otra copia** del script o `docker` directo: la isla es dueña de su
  dockerd. Lo que este plan cierra es el camino instalado (`/usr/local/sbin/isla-desplegar`), que no acepta una conf
  que no sea la de root.
- Quitar `build:` de los compose o cambiar el compose de alguna isla; migrar portal, control o calify a imagen
  firmada.
- Fusión automática del PR de canales o despliegue automático tras el merge: no se hace nunca.
- Revertir migraciones de base de datos en la vuelta atrás (sigue igual que hoy).

PLAN_LISTO
