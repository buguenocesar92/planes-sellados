# Rescate de Hefesto: el TOCTOU y los fallos de extraccion del kit de Appsmith (9-dic-2026)

Carril: MiniMax (constructor). Sin push, sin PR, sin merge, sin despliegue: solo commit local.

Cierra el punto 3 (pendiente) de `~/Dev/reports/rescate-scripts-9dic.md`: el mismo patron vulnerable
que se corrigio en los cinco kits `hefesto-*-supabase-odoo`, en **otra familia** de scripts (el
volumen Docker de Appsmith) que habia quedado fuera de alcance.

## Donde esta el commit

| | |
|---|---|
| Repo | `hefesto-apps-internas-appsmith` (`Hefesto-spa/hefesto-apps-internas-appsmith`) |
| Rama | `feature/minimax-rescate-toctou-appsmith-20261209` (desde `origin/develop` = `7697437`) |
| Commit | `5d9710c` |
| Worktree | `~/Dev/ai-worktrees/hefesto-apps-internas-appsmith-minimax-rescate-toctou-20261209` |

**Por que un worktree y no el checkout principal.** El checkout principal (`~/Dev/personal/mvp/...`,
rama `coolify`) tiene **trabajo sin commitear de otro carril** en los mismos tres ficheros
(`scripts/lib-comun.sh`, `scripts/respaldo.sh`, `scripts/restaurar.sh`: cifrado con age, bloque del
contrato en el manifiesto) mas `tests/` sin versionar. Commitar ahi habria metido en mi commit
cambios ajenos, que el `CLAUDE.md` del repo prohibe. El worktree sale de `origin/develop`, que es
la rama de integracion (ahi viven `respaldo_contrato.py` y `respaldo_firma.py`, el canonico del
guard, **sin tocar**). El checkout principal queda exactamente como estaba.

## Los cuatro defectos y como quedaron

### 1. TOCTOU (MEDIO) - se verificaba un fichero y se extracia en otro paso

Antes: `sha256sum -c SHA256SUMS` (linea 106), luego listado del tar, luego `tar xzf -` al volumen
(linea 208). Tres lecturas de la misma ruta en tres momentos distintos: entre la verificacion y la
extraccion el payload podia cambiar.

Ahora (`scripts/restaurar.sh`):

- **Copia privada**: el payload se copia a un temporal `0700` (`mktemp -d`, lineas 196-202) y se
  limpia con `trap` al salir.
- **Todas las guardas van sobre la copia**: digest frente al manifiesto y al `SHA256SUMS`
  (211-215), rutas absolutas y `..` (222-228), enlaces simbolicos y duros (231-233) y barrido de
  credenciales por nombre y por contenido (242-244).
- **El digest de la copia se recalcula JUSTO ANTES de extraer** (329-331). Si no cuadra:
  `rechazado-checksum` y no se extrae nada.
- La ruta que se verifica y la que se extrae son la MISMA.

### 2. Extraccion insegura (MEDIO) - el tar decidia dueno, permisos y bits setuid

Antes: `docker run ... tar xzf - --no-same-owner --no-same-permissions` (linea 208). Como root en
el contenedor, el tar restauraba el modo del archivo, **setuid y setgid incluidos**; no habia
`--no-overwrite-dir` ni limpieza de bits, y el dueno previsto no se aplicaba de ninguna forma.

Ahora:

- El comando de extraccion se construye en **una sola funcion**,
  `snippet_extraccion_segura` (`lib-comun.sh` 166-177), que se usa tal cual en el host (en las
  pruebas, sobre un directorio) y dentro del contenedor (sobre el volumen): lo que se prueba es
  lo que se ejecuta.
- `--no-same-owner --no-same-permissions --no-overwrite-dir`, mas
  `find . \( -perm -4000 -o -perm -2000 \) -exec chmod u-s,g-s {} +` explicito.
- `--propietario USUARIO[:GRUPO]` (nuevo) se resuelve a numerico (`resolver_propietario`,
  `lib-comun.sh` 194-215) y se **reaplica explicitamente despues** de extraer (`chown -R`).

### 3. Guarda asimetrica (MEDIO) - la exclusion y su verificacion no cubrian lo mismo

Antes no habia exclusion ni verificacion: el respaldo se llevaba el volumen entero y la
restauracion no miraba credenciales. Y `env_included` no existia en el manifiesto.

Ahora hay **un modulo unico** con las reglas, `scripts/reglas_credenciales.py`, que usan las dos
caras: el respaldo excluye por nombre con esas reglas y la restauracion verifica con **las
mismas**, por nombre y ademas por contenido (asignaciones `PASSWORD|SECRET|TOKEN|KEY=` al
principio de linea).

- Reglas (modulo 39-67): familia `.env` entera, `*.pem/.key/.p12/.pfx/.jks/.keystore`,
  `credentials*.json`, `id_rsa*`, y nombres que contengan `secret`, `secreto`, `credencial`,
  `credential` o `passwd`. La regla decide por **cualquier parte del camino**, no solo por el
  nombre del fichero: es lo que hace `tar --exclude` y por eso las dos caras tienen que usar la
  misma.
- **La trampa evitada**: la exclusion NO es `tar --exclude`. La lista se arma con el listado de
  miembros del volumen y se le pasa a `tar --no-recursion --null -T -` (`respaldo.sh` 213-232):
  solo se quitan **ficheros**, los directorios siempre viajan. Con `--exclude='*secret*'` un
  `secretos/` se iba entero con su contenido, en silencio. Verificado en el test: el directorio
  `./secretos/` esta en el tar y `secretos/notas.txt` no.
- **Lo excluido queda escrito en la auditoria** (`backup-excluye`, `respaldo.sh` 365-371), y
  tambien las excepciones que si viajan (`backup-excepcion`, 372-375).
- **`env_included: false` se escribe solo si la comprobacion paso**: el barrido de secretos del
  volumen se hace ANTES de escribir el manifiesto (`respaldo.sh` 242-246); si falla, el script
  muere y no hay manifiesto ni marcador `COMPLETO` (`respaldo.sh` 317-322).

### 4. Integridad no autentica (MEDIO) - el digest esperado estaba dentro del mismo respaldo

Antes: el `SHA256SUMS` y el sha256 del manifiesto viven dentro del paquete: detectan corrupcion,
no manipulacion (quien puede escribir ahi cambia a la vez el payload y su hash).

Ahora:

- `scripts/respaldo.sh` escribe el digest del payload en la auditoria, que vive **fuera** del
  repositorio (`respaldo.sh` 352-362): es la copia de confianza.
- `scripts/restaurar.sh` acepta `--sha256-esperado HEX` (validado, 179-184) y lo compara con el
  digest que declara el paquete **antes de tocar nada** (185-188). Si no coincide:
  `rechazado-digest-externo`. Sin ese argumento, el aviso dice que el checksum **solo detecta
  corrupcion, no manipulacion** (190) y la auditoria registra `digest_externo=no`.
- La restauracion deja **auditoria append-only** (regla 12 del contrato, que hasta ahora no
  existia en este kit): origen, sha256 verificado, destino, resultado y `digest_externo`.

## Bloqueo previo que aparecio de paso (y que estaba roto de verdad)

`configurar_compose` (`lib-comun.sh` 42-46) leia **`$RAIZ_KIT` como si fuera una variable**
cuando `RAIZ_KIT` es una **funcion**. Con `set -u` eso aborta el script entero al arrancar, y
`configurar_compose` la llaman los dos scripts del ciclo: **`scripts/respaldo.sh` y
`scripts/restaurar.sh` estaban rotos y no llegaban ni a empezar**. No es del encargo, pero sin
arreglarlo no se podia probar nada, asi que va en este commit.

## Adaptaciones a esta familia (el patron es el mismo, el volumen no)

1. **Volumen Docker**: la copia privada y las guardas son locales (en el host, sobre el
   temporal `0700`); la extraccion sigue siendo dentro del contenedor, pero con el comando
   generado por la funcion compartida.
2. **`docker.env` es una excepcion documentada** (modulo 45-50): lleva
   `APPSMITH_ENCRYPTION_PASSWORD` y `APPSMITH_ENCRYPTION_SALT`, y sin ellas las credenciales de
   las fuentes de datos de la instancia restaurada quedan **indescifrables**. Viaja, y queda
   anotado en la auditoria (`backup-excepcion`) y en el manifiesto (`env_excepciones`).
3. **El barrido de contenido se limita a ficheros de texto de hasta 1 MiB** (modulo 66-67): el
   volumen trae el bundle del cliente (megabytes de JavaScript) y las bases de datos embebidas
   (binarios). Barrerlos enteros daria falsos positivos (`const API_KEY = ...` en el bundle) y
   dejaria **todos** los respaldos sin poder publicarse. Los ficheros grandes siguen cubiertos
   por su nombre.
4. **La copia en frio lee el volumen dos veces**: una para el listado de miembros (sin comprimir,
   solo metadatos) y otra para empaquetar solo lo que viaja. El coste es de E/S, no de CPU: el
   gzip sigue siendo el que manda. La alternativa (filtrar en local con un staging) cuesta el
   doble de disco en un VPS chico.
5. **Los enlaces simbolicos y duros se excluyen del respaldo** y quedan anotados: la
   restauracion los rechaza, asi que un paquete que los trajera no seria restaurable.

## Ficheros tocados (7)

| Fichero | Que cambia |
|---|---|
| `scripts/restaurar.sh` | copia privada 0700, guardas sobre la copia, digest recalculado antes de extraer, digest de fuera de banda, extraccion sin confiar en el tar, `--propietario`, auditoria (lineas 22-46, 63-75, 88-121, 129-140, 165-244, 246-273, 325-346, 348-365) |
| `scripts/respaldo.sh` | exclusion por lista de ficheros (`tar --no-recursion --null -T -`), barrido de secretos antes del manifiesto, `env_included` solo si paso, auditoria con el digest y las exclusiones (lineas 51, 65-69, 85, 97, 191-246, 298-323, 352-375) |
| `scripts/lib-comun.sh` | arreglo de `RAIZ_KIT` (42-46) y 11 funciones compartidas: reglas de credenciales, escaner, snippet de extraccion, extraccion segura, resolucion de propietario, digests, auditoria (42-46, 124-255) |
| `scripts/reglas_credenciales.py` | nuevo: las reglas, en un solo sitio, para las dos caras de la guarda (39-260) |
| `tests/respaldo_volumen.bats` | nuevo: 17 casos |
| `tests/ayudante-volumen.bash` | nuevo: helpers, doble de tar, constructor de tar |
| `tests/doble-docker.sh` | nuevo: doble de docker (emula el volumen con un directorio local) |

No se toco `respaldo_contrato.py`, `respaldo_firma.py`, `backup.py`, `restore.py`, `check_backup.py`
ni `tests/backup_restore.bats` (el canonico del guard y su suite).

## Casos de test y resultado

Suite nueva: `bats tests/respaldo_volumen.bats` (17 casos). Suite completa del kit:
`bats tests/` da **20/20** (los 3 del canonico Python mas los 17 nuevos).

| # | Caso | Resultado |
|---|---|---|
| 1 | el camino bueno: el respaldo valido se restaura y queda auditado | ok |
| 2 | **(a)** el payload que cambia entre la verificacion y la extraccion se rechaza | ok (`rechazado-checksum`, el volumen queda vacio) |
| 3 | **(b)** un fichero con bit setuid no sale setuid y el tar recibe las tres negativas | ok (ni setuid ni setgid; `--no-same-owner --no-same-permissions --no-overwrite-dir` en la llamada real al tar) |
| 4 | la limpieza de setuid/setgid se ejecuta sobre el destino | ok (fichero con el bit puesto antes de extraer: sale sin el) |
| 5 | **(c)** un tar con `credenciales.json` se rechaza | ok (`rechazado-secretos`) |
| 6 | **(c)** un tar con un `API_TOKEN=...` dentro se rechaza | ok (`rechazado-secretos`) |
| 7 | el respaldo con una asignacion de secreto dentro no escribe manifiesto | ok (tampoco escribe `COMPLETO`) |
| 8 | **(d)** el digest de fuera de banda manda: un payload manipulado se rechaza | ok (`rechazado-digest-externo`) |
| 9 | con el digest de fuera de banda correcto el respaldo se restaura | ok (`digest_externo=si`) |
| 10 | sin digest de fuera de banda el aviso dice que solo se detecta corrupcion | ok |
| 11 | **(e)** un directorio con nombre de credenciales no se pierde: solo se excluyen sus ficheros | ok (`./secretos/` en el tar, `secretos/notas.txt` no) |
| 12 | lo que se excluye por nombre de credencial queda escrito en la auditoria | ok (`backup-excluye ... nombre=./secretos/notas.txt`) |
| 13 | el respaldo escribe el digest del payload FUERA del paquete | ok (`backup ... sha256=... resultado=completed`) |
| 14 | el manifiesto declara `env_included` solo si la comprobacion paso | ok |
| 15-17 | shellcheck, `bash -n` y `py_compile` | ok |

**ROJO comprobado.** Con los scripts originales (y solo las opciones nuevas, para que el fallo
fuera por los defectos y no por la CLI): `bats tests/respaldo_volumen.bats` da **rc=1, 14 de 17
en rojo**, cada uno por su motivo: *"el script.restore el payload que cambio bajo sus pies"*,
*falta `--no-overwrite-dir` en la llamada al tar*, *se.restore un tar con credenciales*, *se.restore
un tar con una asignacion de secreto*, *acepto un payload manipulado con el digest de fuera de
banda*, *los ficheros de credencial viajaron*, *no hay aviso de corrupcion*, *no hay
`backup-excluye`*, *no hay `env_included`*. El camino bueno (caso 1) pasaba en rojo tambien: el
fallo de las guardas no rompia la restauracion, rompia la seguridad.

Con el arreglo: **rc=0, 17/17**.

**Como se prueba sin Docker.** `tests/doble-docker.sh` es un doble de `docker` que emula el
volumen con un directorio local y el estado del contenedor con un fichero; el script real de
restauracion se ejecuta entero (parametros, guardas, extraccion, auditoria). Ningun contenedor real,
ningun volumen real, ningun dato real: todo en `mktemp -d`.

## Escáneres

- `red-team-fuzzer .` da 0 ALTO, 0 MEDIO, rc=0.
- `universal-pattern-detector --with-semgrep .` da 0 ALTO, 0 MEDIO, 0 BAJO, rc=0.
- `gitleaks detect --source . --no-banner --redact --exit-code 1` da "no leaks found", rc=0.
- `shellcheck -S warning -x scripts/*.sh` da rc=0. `python3 -m py_compile scripts/*.py` da rc=0.
- El hook de `pre-commit` (strix-guard) lanzo su escaneo en segundo plano pero **no genero
  informe**: "ya hay otro escaneo de strix-guard corriendo" (es su propio guard de concurrencia, no
  un hallazgo). Los tres escaneres del encargo, si, pasaron en 0.

## Pendiente

1. **Firma asimetrica del manifiesto**: no implementada (era opcional en el encargo). Sin ella, el
   digest de fuera de banda depende de que el operador lo conserve y lo pase bien. El canonico del
   repo (`respaldo_firma.py`, Ed25519) ya lo resuelve para la familia Python: **la familia Bash
   deberia heredarlo** en vez de seguir con un digest que depende de la disciplina del operador.
2. **La lista de exclusion hay que contrastarla con un volumen real de Appsmith**: aqui no hay
   instancia, todo es sintetico. Si el volumen trajera un directorio cuyo nombre case con la
   denylist y SUS ficheros fueran necesarios para funcionar, se perderian (quedan vacios). La
   auditoria lo dice, pero conviene revisarlo contra un volumen de verdad antes de confiar en el.
3. **La ventana TOCTOU residual**: entre el recalculo del digest (linea 329) y la lectura del tar
   por el `tar` queda un hueco que solo puede cerrar quien pueda escribir en el temporal `0700`
   (el operador o root). Cerrarlo del todo exige extraer a un staging y verificar ANTES de
   promover el contenido al volumen: es mas cambio del que pedia el encargo.
4. **El bit setuid no se puede probar de verdad sin root**: el tar como usuario normal ya lo
   descarta. Los tests comprueban las tres negativas en la llamada real al tar y la limpieza
   sobre un fichero con el bit puesto (caso 4), que es lo que se puede comprobar aqui.
5. **La familia Python y la Bash siguen siendo dos caminos**: `respaldo.sh`/`restaurar.sh` (el
   volumen Docker) y `backup.py`/`restore.py` mas `respaldo_contrato.py` (el canonico). Arreglada
   la Bash, convendria decidir si se deja una sola, porque hoy tienen guardas distintas.
6. **El checkout principal tiene trabajo sin commitear de otro carril** en los mismos tres
   scripts (cifrado con age, bloque del contrato) y en `tests/` sin versionar. Al integrar esta
   rama habra que fusionar esos cambios: `scripts/lib-comun.sh` y `scripts/respaldo.sh` se tocan
   en las dos partes. Nada de eso se toco aqui.
7. **Sin push, PR ni merge**: el commit `5d9710c` es local, en la rama
   `feature/minimax-rescate-toctou-appsmith-20261209` del worktree. La integracion en `develop`
   es manual y la decide Cesar.
